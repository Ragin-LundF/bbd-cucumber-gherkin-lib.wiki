# Configuration

* [Support JUnit 5](#support-junit-5)
* [Base Configuration](#base-configuration)
    * [Support for database-less applications](#support-for-database-less-applications)
    * [Base token definition](#base-token-definition)
    * [Predefined ScenarioContext values](#predefined-scenariocontext-values)
    * [Base URL definition](#base-url-definition)
    * [Multiple ports and services](#multiple-ports-and-services)
      * [Routing rules](#routing-rules)
      * [Keeping the application port for /actuator](#keeping-the-application-port-for-actuator)
    * [Proxy support](#proxy-support)
      * [Runtime proxy sentence](#runtime-proxy)
    * [Disable SSL verification](#disable-ssl-verification)
* [Database Support](#database-support)
* [Security Scan Support](#security-scan-support)
* [CVE Scan Support](#cve-scan-support)


## Support JUnit 5

> **Since 3.12.0 (Cucumber 8) the jUnit Platform has to be 6.1 or later.** Spring Boot 4.2, required
> since 4.0.0, manages it — see [Installation — jUnit 6.1 and Cucumber 8](Installation#junit-61-and-cucumber-8).

Example:
```kotlin
package com.ragin.bdd.cucumbertests

import com.ragin.bdd.cucumber.constants.BddLibConfigConstants
import io.cucumber.junit.platform.engine.Constants
import org.junit.platform.suite.api.ConfigurationParameter
import org.junit.platform.suite.api.ExcludeTags
import org.junit.platform.suite.api.IncludeEngines
import org.junit.platform.suite.api.SelectClasspathResource
import org.junit.platform.suite.api.Suite

@Suite
@IncludeEngines("cucumber")
@SelectClasspathResource("features")
@ConfigurationParameter(
    key = Constants.GLUE_PROPERTY_NAME,
    value = "com.ragin.bdd.cucumber.glue, " +
            "com.ragin.bdd.cucumber.hooks, " +
            "com.ragin.bdd.cucumbertests.hooks"
)
@ConfigurationParameter(
    key = Constants.PLUGIN_PROPERTY_NAME,
    value = "json:build/reports/cucumber/cucumber.json, " +
            "html:build/reports/cucumber/cucumber.html, " +
            "junit:build/reports/cucumber/cucumber.xml, " +
            BddLibConfigConstants.Plugin.PLUGIN_PROPERTY_VALUES_DEFAULT
)
@ConfigurationParameter(key = Constants.PLUGIN_PUBLISH_ENABLED_PROPERTY_NAME, value = "true")
// @ConfigurationParameter(key = Constants.FILTER_TAGS_PROPERTY_NAME, value = "not @ignore")
@ExcludeTags("ignore")
class CucumberRunner
```

The last plugin entry adds the library's own console formatter and the run summary.
Cucumber cannot register a plugin by itself, so it is appended to the plugins the project already
configures. Leaving it out costs only the scenario and step tree on the console — the request and
response lines come from the logging framework and need no plugin at all.
See [Reporting](Reporting).

> `BddLibConfigConstants.Plugin.PLUGIN_PROPERTY_VALUES_DEFAULT` expands to
> `com.ragin.bdd.cucumber.plugin.BddPrettyFormatter, summary`. Use
> `BddLibConfigConstants.Plugin.BDD_PRETTY` to add the formatter without the run summary.

## Base Configuration

### Support for database-less applications

> This setting only matters when the full library (`bdd-cucumber-gherkin-lib`) is used, or
> `bdd-cucumber-gherkin-lib-db` is otherwise on the classpath. A project that only depends on
> `bdd-cucumber-gherkin-lib-rest` has no database beans and does not need it.

To configure the library to run database-less, it is necessary to set up the following configuration in the `application.yaml` file:

application.properties:
```properties
cucumberTest.databaseless=true
```

or

application.yaml:
```yaml
cucumberTest:
  databaseless: true
```

If the `databaseless` key is not true or missing, the library tries to instantiate the database related beans.

In some cases it is required to disable the database autoconfiguration of Spring Boot:


application.properties:
```properties
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration, org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
```

or

application.yaml:
```yaml
spring:
  autoconfigure:
    exclude: org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration, org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
```

or as annotation:

```java
@EnableAutoConfiguration(exclude = {DataSourceAutoConfiguration.class, DataSourceTransactionManagerAutoConfiguration.class, HibernateJpaAutoConfiguration.class})
@SpringBootApplication
public class Application {
  public static void main (String[] args) {
    ApplicationContext ctx = SpringApplication.run(Application.class, args);
  }
}
```

Please also make sure that the `@ContextConfiguration` annotation does not contain the `DatabaseExecutorService.class`.

### Base token definition
To define a default token those two parameters can be set in the properties:

`application.properties`:
```properties
cucumberTest.authorization.bearerToken.default=default_token_for_authorized_endpoints 
cucumberTest.authorization.bearerToken.noscope=second_token_for_alternatives
```

or

`application.yaml`:
```yaml
cucumberTest:
  authorization:
    bearerToken:
      default: "default_token_for_authorized_endpoints" 
      noscope: "second_token_for_alternatives"
```

> **Changed in 3.8.0:** The tokens are bound as configuration properties, so the kebab-case form
> `cucumberTest.authorization.bearer-token.noscope` is accepted as well. When `noscope` is not
> configured, [Define That a Token Without Scopes Should Be Used](Steps-Given-Authentication#define-that-a-token-without-scopes-should-be-used)
> sends no token instead of the literal string `none`.

### Predefined ScenarioContext values
In order to predefine some global `ScenarioContext` values outside the gherkin definition,
it is possible to add them to the `application.yaml`/`application.properties` file.

The key `cucumberTests.scenario-context` allows to define a set of key/value pairs for the `ScenarioContext` map:

application.yaml
```yaml
cucumberTests:
  scenario-context:
    CTX_PRE_DEFINED_USER: Pre Defined
    CTX_PRE_DEFINED_FIRST_ID: abcdefg
```

application.properties
```properties
cucumberTests.scenario-context.CTX_PRE_DEFINED_USER=Pre Defined
cucumberTests.scenario-context.CTX_PRE_DEFINED_FIRST_ID=abcdefg
```

If many tests require the same data over and over again,
it doesn't make sense to copy and maintain it in every feature.

By defining it in the `application` file, it can be defined once and used everywhere.

For an example, please have a look at:
* Configuration: [application.yml](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/bdd-cucumber-gherkin-lib/src/test/resources/application.yml)
* Test: [global_config/global_config.feature](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/bdd-cucumber-gherkin-lib/src/test/resources/features/global_config/global_config.feature)


### Base URL definition
If the test library should be used for various tests in an outsourced test repository.

It is possible to overwrite the `protocol`, `host` and `port` in the `application.yaml`/`application.properties`:

application.properties:
```properties
cucumberTest.server.protocol=http
cucumberTest.server.host=localhost
cucumberTest.server.port=80
```

or

application.yaml:
```yaml
cucumberTest:
    server:
      protocol: "http"
      host: "localhost"
      port: 80
```

_All parameters are optional. If nothing is being defined, it uses the default `http://localhost:<LocalServerPort>`._

### Multiple ports and services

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

Every key is optional, so a service that only needs a different port is one line.

`base-path` is prepended to every URL of the service. `path-prefixes` only decides which service a
path is routed to and is never added to the URL. Use `path-prefixes` when the feature file already
spells the prefix out (`"/actuator/health"`) and `base-path` when it does not (`"/health"`).

`protocol`, `host`, `port` and `base-path` may contain `${...}` placeholders. They are resolved when
the request runs and not when the properties are bound, so a random port is always the current one.
A placeholder that cannot be resolved fails the step that uses the service, naming the property — a
service that is never addressed cannot break a scenario.

#### Routing rules

For every request, in this order:

1. If the scenario selected a service with [Select the Target Service](Steps-Given#select-the-target-service), that service is used.
2. Otherwise the path — including the base path from [Set Base Path for URLs](Steps-Given#set-base-path-for-urls) — is matched against the `path-prefixes` of every known service. The longest matching prefix wins, and a tie is broken by service name.
3. Otherwise the request goes to `server`.

The resulting URL is `<protocol>://<host>:<port><base-path><path>`.

Two error messages come out of this resolution:

* `Unknown service 'x'. Known services: management, server` — the name in the step matches neither a
  detected nor a configured service. The message lists every name available at that moment.
* `Service 'x' has unresolved placeholders: ${...}` — a `${...}` in the service configuration does
  not exist in the Spring environment. Check the spelling, and check that the property is set before
  the request runs; a Testcontainers port has to be registered with `@DynamicPropertySource` or an
  `ApplicationContextInitializer`.

Both fail the step instead of being reported as a missing response.

#### Keeping the application port for /actuator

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

### Proxy support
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

#### Runtime proxy

```gherkin
Given that a proxy with host "<string>" and port "<string>" is configured
```
Both the host and the port can either be the host/proxy or a variable from the `ScenarioStateContext`.

This helps, for example, to set proxies started via test containers (e.g. Burp Scanner or Mock Server) during the test.
This way it is not necessary to assign a fixed port to the proxy.
This can then be written in another sentence or after starting a proxy container in the `ScenarioContext`.

Alternatively, the proxy can also be written directly to the `ScenarioStateContext`:

```kotlin
ScenarioStateContext.current().dynamicProxyHost = "localhost"
ScenarioStateContext.current().dynamicProxyPort = "8808"
```

### Disable SSL verification
Along with proxy support, it may be necessary to disable SSL validation as well.

This can be configured via:

application.properties:
```properties
cucumberTest.ssl.disableCheck=true
```

or

application.yaml:
```yaml
cucumberTest:
  ssl:
    disableCheck: true
```

_Default is false._


## Database Support

### Enable database support

Database support is active by default. To run without a database, set:

`application.properties`:
```properties
cucumberTest.databaseless=true
```

`application.yaml`:
```yaml
cucumberTest:
  databaseless: true
```

In some cases it is also necessary to disable Spring Boot's database autoconfiguration:

`application.yaml`:
```yaml
spring:
  autoconfigure:
    exclude: >
      org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration,
      org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
```

Or as an annotation on your application class:
```java
@EnableAutoConfiguration(exclude = {
    DataSourceAutoConfiguration.class,
    DataSourceTransactionManagerAutoConfiguration.class,
    HibernateJpaAutoConfiguration.class
})
```

Also ensure the `@ContextConfiguration` annotation does not include `DatabaseExecutorService.class`.

In `databaseless` mode the database steps are skipped rather than executed. Each skipped step is
logged as a warning naming what was not executed, so a feature that still uses a database step does
not fail silently.

### Automatic database reset

Before every scenario the library looks for `bdd-cucumber-gherkin-lib/src/test/resources/database/reset_database.xml`.
If present, this [Liquibase](https://www.liquibase.org) file is executed to reset the database state (truncate, delete, re-insert fixtures, etc.).

### Troubleshooting: H2 connection closed

> **Changed in 3.8.0:** The Liquibase connection is always closed after use, so this error no longer
> occurs. `cucumberTest.liquibase.closeConnection` is still accepted but has no effect and will be
> removed in the next major release. Remove it from your configuration.

For database step sentences, see [Common — Database](Steps-Common-Database).


## Security Scan Support

The DAST security scan lives in its own module (`bdd-cucumber-gherkin-lib-security`) and is
configured under the `cucumbertest.security` prefix. It is off by default — while
`cucumbertest.security.enabled` is `false`, every hook and step of the module is a no-op, so the
dependency can stay on the test classpath of the regular Cucumber run.

```yaml
cucumbertest:
    server:
        protocol: http
        host: host.testcontainers.internal
        port: ${server.port}

    security:
        enabled: true
        target:
            host: host.testcontainers.internal
            exposed-ports:
                - ${server.port}
```

Because the application under test runs on the host while the scanner runs in a container, the scan
profile has to point `cucumbertest.server.host` at the Testcontainers host alias — otherwise the
scanner cannot reach the application.

The report directory is set in the profile (`cucumbertest.security.report.output-dir`); a system
property of the same name overrides it. Since 3.14.1 `cucumbertest.security.report.templates` lists
every report to write (default: the library's own `bdd-modern-plus` HTML and `traditional-xml`) — see
[Security Scan — Reports](Security-Scan#reports).

Accepted findings are dropped with `cucumbertest.security.alerts.ignored-rule-ids` (a whole rule) or,
since 3.13.0, with `cucumbertest.security.alerts.alert-filter` (a rule limited to a url, parameter,
attack, evidence or HTTP methods, with any new risk) — see
[Security Scan — Alert filters](Security-Scan#alert-filters). Since 3.15.0
`cucumbertest.security.report.include-suppressed-alerts: true` still lists them in the reports for a
review.

ZAP records every message of the run in its session database, which can grow to several GB. Since
3.16.0 `cucumbertest.security.scanner.max-request-body-size`, `max-response-body-size` and
`container-log-max-size` cap it — see [Security Scan — Disk usage](Security-Scan#disk-usage).

When the actuator runs on its own [management port](#multiple-ports-and-services), the scanner only
reaches it if that port is listed in `target.exposed-ports`; with `RANDOM_PORT` a
`${management.server.port}` placeholder resolves to `0` there. Running the actuator on the
application port (`management.server.port: ${server.port}`) avoids this — see
[Security Scan — Management port](Security-Scan#management-port).

The full property table, the runner and Gradle setup, the sentences and the replay mode are on
[Security Scan (DAST)](Security-Scan).


## CVE Scan Support

The CVE scan of the dependencies lives in its own module (`bdd-cucumber-gherkin-lib-security-cve`)
and is configured under the `cucumbertest.security.cve` prefix. It is independent of the DAST scan
and off by default — while `cucumbertest.security.cve.enabled` is `false`, every step is a no-op.
Its glue is `BddLibConfigConstants.GLUE_PROPERTY_VALUES_SECURITY_CVE`.

```yaml
cucumbertest:
    security:
        cve:
            enabled: true
            vulnerabilities:
                excluded-packages:
                    - "org.junit*:*"
                    - "io.cucumber:*"
                    - "org.testcontainers:*"
            report:
                output-dir: build/reports/cve-scan
```

The full property table, the database sources, the runner and Gradle setup and the sentences are on
[CVE Scan of the Dependencies](CVE-Scan).
