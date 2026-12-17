# Configuration

* [Support JUnit 5](#support-junit-5)
* [Base Configuration](#base-configuration)
    * [Base token definition](#base-token-definition)
    * [Predefined ScenarioContext values](#predefined-scenariocontext-values)
    * [Base URL definition](#base-url-definition)
    * [Services, proxy, SSL and REST clients](#services-proxy-ssl-and-rest-clients)
* [Database Support](#database-support)
* [Security Scan Support](#security-scan-support)
* [CVE Scan Support](#cve-scan-support)

More configuration pages: [Services and Ports](Configuration-Services) ·
[HTTP Client](Configuration-HTTP-Client) · [Reporting](Reporting) (log output).


## Support JUnit 5

> **Since 3.12.0 (Cucumber 8) the jUnit Platform has to be 6.1 or later.** Spring Boot 4.2, required
> since 4.0.0, manages it — see [Upgrading — jUnit 6.1 and Cucumber 8](Upgrading#junit-61-and-cucumber-8-3120).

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

> **Parallel scenarios are not supported.** The [ScenarioContext](Concepts#scenariocontext) is global
> and shared by all scenarios, so keep `cucumber.execution.parallel.enabled` off.

The last plugin entry adds the library's own console formatter and the run summary.
Cucumber cannot register a plugin by itself, so it is appended to the plugins the project already
configures. Leaving it out costs only the scenario and step tree on the console — the request and
response lines come from the logging framework and need no plugin at all.
See [Reporting](Reporting).

> `BddLibConfigConstants.Plugin.PLUGIN_PROPERTY_VALUES_DEFAULT` expands to
> `com.ragin.bdd.cucumber.plugin.BddPrettyFormatter, summary`. Use
> `BddLibConfigConstants.Plugin.BDD_PRETTY` to add the formatter without the run summary.

## Base Configuration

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

The key `cucumberTest.scenario-context` allows to define a set of key/value pairs for the `ScenarioContext` map:

application.yaml
```yaml
cucumberTest:
  scenario-context:
    CTX_PRE_DEFINED_USER: Pre Defined
    CTX_PRE_DEFINED_FIRST_ID: abcdefg
```

application.properties
```properties
cucumberTest.scenario-context.CTX_PRE_DEFINED_USER=Pre Defined
cucumberTest.scenario-context.CTX_PRE_DEFINED_FIRST_ID=abcdefg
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

### Services, proxy, SSL and REST clients

These topics have their own pages:

| Topic | Page |
|-------|------|
| Multiple ports and services, routing, `/actuator` | [Configuration — Services and Ports](Configuration-Services) |
| Proxy, runtime proxy sentence | [Configuration — HTTP Client](Configuration-HTTP-Client#proxy-support) |
| Disable SSL verification, host name check | [Configuration — HTTP Client](Configuration-HTTP-Client#disable-ssl-verification) |
| Multiple REST clients, mutual TLS with SSL bundles | [Configuration — HTTP Client](Configuration-HTTP-Client#multiple-rest-clients) |
| Custom HTTP client in code | [Extending — Configure the HTTP client](Extending#configure-the-http-client) |


## Database Support

### Enable database support

Database support is active by default. To run without a database, set:

> This setting only matters when the full library (`bdd-cucumber-gherkin-lib`) is used, or
> `bdd-cucumber-gherkin-lib-db` is otherwise on the classpath. A project that only depends on
> `bdd-cucumber-gherkin-lib-rest` has no database beans and does not need it.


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

The Liquibase connection is always closed after use (since 3.8.0), so this error no longer occurs.
The old flag `cucumberTest.liquibase.closeConnection` was **removed in 4.1.0** — remove it from your
configuration.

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

When the actuator runs on its own [management port](Configuration-Services#multiple-ports-and-services), the scanner only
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
