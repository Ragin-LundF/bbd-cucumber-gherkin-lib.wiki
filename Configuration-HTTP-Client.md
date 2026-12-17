# Configuration — HTTP Client

How the library sends its requests: proxy, TLS checks and several REST clients.
To change the client in code (interceptors, mutual TLS by hand), see
[Extending — Configure the HTTP client](Extending#configure-the-http-client).

* [Proxy support](#proxy-support)
  * [Runtime proxy](#runtime-proxy)
* [Disable SSL verification](#disable-ssl-verification)
* [Multiple REST clients](#multiple-rest-clients)
  * [Which client a request uses](#which-client-a-request-uses)
  * [Rules](#rules)

## Proxy support
This can be useful to use the cucumber tests together with [burp-scanner](https://portswigger.net/burp/vulnerability-scanner).

The proxy can be configured with:

application.properties:
```properties
cucumberTest.proxy.host=localhost
cucumberTest.proxy.port=8866
```

or

application.yaml:
```yaml
cucumberTest:
  proxy:
    host: localhost
    port: 8866
```
The host can be an IP or a domain. The port must be higher than 0.
If a condition is not met, the proxy is not set.

_Default is deactivated._

### Runtime proxy

```gherkin
Given that a proxy with host "<string>" and port "<string>" is configured
```
Both the host and the port can either be the host/proxy or a variable from the `ScenarioStateContext`.

This helps, for example, to set proxies started via test containers (e.g. Burp Scanner or Mock Server) during the test.
This way it is not necessary to assign a fixed port to the proxy.
This can then be written in another sentence or after starting a proxy container in the `ScenarioContext`.

Alternatively, the proxy can also be written directly to the `ScenarioStateContext`:

```kotlin
ScenarioStateContext.dynamicProxyHost = "localhost"
ScenarioStateContext.dynamicProxyPort = 8808
```

The proxy is global: every [REST client](#multiple-rest-clients) uses it.

## Disable SSL verification
Along with proxy support, it may be necessary to switch off the certificate checks. There are two
independent switches, both `false` by default:

| Property | Effect |
|----------|--------|
| `cucumbertest.ssl.disable-check` | Trusts every certificate. The host name is **still checked**, so a certificate issued for another host is rejected. |
| `cucumbertest.ssl.disable-hostname-check` | Accepts a trusted certificate that was issued for another host name. New in 4.1.0. |

Set both to accept any certificate for any host.

application.properties:
```properties
cucumbertest.ssl.disable-check=true
cucumbertest.ssl.disable-hostname-check=true
```

or

application.yaml:
```yaml
cucumbertest:
  ssl:
    disable-check: true
    disable-hostname-check: true
```

The camelCase form (`disableCheck`) is accepted as well.

Both switches also exist per client — see [Multiple REST clients](#multiple-rest-clients).
For mutual TLS, use an SSL bundle on a [named client](#multiple-rest-clients) or
[configure the client in code](Extending#configure-the-http-client).

## Multiple REST clients

> **Added in 4.1.0.**

A suite can use several HTTP clients, for example one with mutual TLS and one without. Besides the
built-in client `default`, declare named clients under `cucumbertest.clients.<name>`:

| Key | Meaning |
|-----|---------|
| `ssl-bundle` | A Spring Boot SSL bundle (`spring.ssl.bundle.*`), e.g. key and trust store for mutual TLS. |
| `disable-check` | As `cucumbertest.ssl.disable-check`, for this client. Unset = the global value. Ignored with `ssl-bundle`. |
| `disable-hostname-check` | As `cucumbertest.ssl.disable-hostname-check`, for this client. Unset = the global value. |

```yaml
spring:
  ssl:
    bundle:
      jks:
        partner-mtls:
          keystore: { location: classpath:tls/client.p12, password: secret, type: PKCS12 }
          truststore: { location: classpath:tls/trust.p12, password: secret, type: PKCS12 }
cucumbertest:
  clients:
    partner:
      ssl-bundle: partner-mtls      # Spring Boot SSL bundle with key and trust material
    legacy:
      disable-check: true           # per client; unset = the value of cucumbertest.ssl
      disable-hostname-check: true
  default-client: default           # optional; the client used when nothing else selects one
  services:
    partner-api:
      protocol: https
      host: partner.example.com
      path-prefixes: ["/partner"]
      client: partner               # requests to this service use "partner"
```

```gherkin
# goes to partner-api, so it uses the client "partner"
When executing a GET call to "/partner/orders"
Given that the REST client "legacy" is used
When executing a GET call to "/api/v1/status"
Given that the REST client "default" is used
```

### Which client a request uses

1. The sentence [Select the REST Client](Steps-Given#select-the-rest-client), if the scenario used it.
2. Otherwise the `client` of the [service](Configuration-Services#select-the-rest-client-of-a-service)
   the request goes to, for that request only.
3. Otherwise `cucumbertest.default-client` (unset = `default`).

### Rules

- `default` is reserved: `cucumbertest.clients.default` fails at startup.
- An unknown service client fails at startup, an unknown `default-client` at the first request.
- With `ssl-bundle`, the bundle's trust material decides and `disable-check` is ignored. Only the key
  and trust material of a bundle is used; its protocol and cipher options are not applied.
- Every client is built on first use and follows the [proxy](#proxy-support) sentence and the
  [security scan](Security-Scan) proxy.
- A client that is only set up in code still needs one property line — see
  [Extending — Configure the HTTP client](Extending#configure-the-http-client).

Examples: [features/rest_client/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/bdd-cucumber-gherkin-lib/src/test/resources/features/rest_client/)
