# Configuration — Services and Ports

How the library finds the web servers of the application and which one a request goes to.
For the base server, tokens and the database see [Configuration](Configuration).

* [Multiple ports and services](#multiple-ports-and-services)
* [Routing rules](#routing-rules)
* [Keeping the application port for /actuator](#keeping-the-application-port-for-actuator)
* [Select the REST client of a service](#select-the-rest-client-of-a-service)

## Multiple ports and services

> Applications that start more than one web server are addressed by name. A suite
> with a single web server and no `cucumberTest.services` configuration resolves every URL exactly
> as before.

`cucumberTest.server.*` describes one server. An application that starts a second one — an actuator
on its own port, a side car, a mock — addresses it by a logical name instead, so no protocol, host
or port ever appears in a feature file.

Spring Boot registers a `local.<name>.port` property for every web server it starts, and the library
reads those properties. Both of these are therefore available without any configuration:

| Name | Web server |
|------|------------|
| `server` | The application under test. This is the fallback for every path. |
| `management` | The actuator child context, when it runs on its own port. |

`management` claims the `/actuator` prefix, which is why a plain path is enough to reach it:

```gherkin
Scenario: Read the health endpoint from the management port
  When executing a GET call to "/actuator/health"
  Then I ensure that the status code of the response is 200
```

A server that Spring does not start itself is declared once and then addressed the same way:

application.properties:
```properties
cucumberTest.services.payment-mock.host=localhost
cucumberTest.services.payment-mock.port=${wiremock.server.port}
cucumberTest.services.payment-mock.path-prefixes[0]=/payments
```

or

application.yaml:
```yaml
cucumberTest:
  services:
    payment-mock:
      host: "localhost"
      port: "${wiremock.server.port}"
      path-prefixes: ["/payments"]
```

The same keys override a detected service. To reach the actuator over HTTPS, declare only what
differs:

application.properties:
```properties
cucumberTest.services.management.protocol=https
```

or

application.yaml:
```yaml
cucumberTest:
  services:
    management:
      protocol: "https"
```

| Key | Default |
|-----|---------|
| `protocol` | `cucumberTest.server.protocol`, otherwise `http` |
| `host` | `cucumberTest.server.host`, otherwise `localhost` |
| `port` | the port Spring registered for this name |
| `base-path` | the servlet context path for `server`, empty for every other service |
| `path-prefixes` | `/actuator` for `management`, empty for every other service |
| `client` | none: the scenario's REST client (since 4.1.0, see [below](#select-the-rest-client-of-a-service)) |

Every key is optional, so a service that only needs a different port is one line.

`base-path` is prepended to every URL of the service. `path-prefixes` only decides which service a
path is routed to and is never added to the URL. Use `path-prefixes` when the feature file already
spells the prefix out (`"/actuator/health"`) and `base-path` when it does not (`"/health"`).

`protocol`, `host`, `port` and `base-path` may contain `${...}` placeholders. They are resolved when
the request runs and not when the properties are bound, so a random port is always the current one.
A placeholder that cannot be resolved fails the step that uses the service, naming the property — a
service that is never addressed cannot break a scenario.

## Routing rules

For every request, in this order:

1. If the scenario selected a service with [Select the Target Service](Steps-Given#select-the-target-service), that service is used.
2. Otherwise the path — including the base path from [Set Base Path for URLs](Steps-Given#set-base-path-for-urls) — is matched against the `path-prefixes` of every known service. The longest matching prefix wins, and a tie is broken by service name.
3. Otherwise the request goes to `server`.

The resulting URL is `<protocol>://<host>:<port><base-path><path>`.

The routing decides **where** a request goes. **How** it is sent (TLS, certificates) is decided by the
[REST client](Configuration-HTTP-Client#multiple-rest-clients).

Two error messages come out of this resolution:

* `Unknown service 'x'. Known services: management, server` — the name in the step matches neither a
  detected nor a configured service. The message lists every name available at that moment.
* `Service 'x' has unresolved placeholders: ${...}` — a `${...}` in the service configuration does
  not exist in the Spring environment. Check the spelling, and check that the property is set before
  the request runs; a Testcontainers port has to be registered with `@DynamicPropertySource` or an
  `ApplicationContextInitializer`.

Both fail the step instead of being reported as a missing response.

## Keeping the application port for /actuator

> An application that already runs a management port now answers
> `/actuator/...` from that port instead of returning 404 from the application port.

This is the intended behaviour and needs no change in a feature file. To route `/actuator` back to
the application port, give the management service an empty prefix list:

application.properties:
```properties
cucumberTest.services.management.path-prefixes=
```

or

application.yaml:
```yaml
cucumberTest:
  services:
    management:
      path-prefixes: []
```

An empty list disables automatic routing for that service. It stays reachable through
[Select the Target Service](Steps-Given#select-the-target-service).

## Select the REST client of a service

> **Added in 4.1.0.**

A service can name the [REST client](Configuration-HTTP-Client#multiple-rest-clients) that its
requests use, for example a client with mutual TLS for a partner API:

```yaml
cucumbertest:
  services:
    partner-api:
      protocol: https
      host: partner.example.com
      path-prefixes: ["/partner"]
      client: partner               # requests to this service use the client "partner"
```

The client applies to that request only. The sentence
[Select the REST Client](Steps-Given#select-the-rest-client) wins over it. An unknown client name
fails at startup.

