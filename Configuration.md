# Configuration

* [Support JUnit 5](#support-junit-5)
* [Base Configuration](#base-configuration)
    * [Support for database-less applications](#support-for-database-less-applications)
    * [Base token definition](#base-token-definition)
    * [Predefined ScenarioContext values](#predefined-scenariocontext-values)
    * [Base URL definition](#base-url-definition)
    * [Proxy support](#proxy-support)
      * [Runtime proxy sentence](#runtime-proxy)
    * [Disable SSL verification](#disable-ssl-verification)
* [Database Support](#database-support)


## Support JUnit 5

Example:
```kotlin
package com.ragin.bdd.cucumbertests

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
            "junit:build/reports/cucumber/cucumber.xml"
)
@ConfigurationParameter(key = Constants.PLUGIN_PUBLISH_ENABLED_PROPERTY_NAME, value = "true")
// @ConfigurationParameter(key = Constants.FILTER_TAGS_PROPERTY_NAME, value = "not @ignore")
@ExcludeTags("ignore")
class CucumberRunner
```

## Base Configuration

### Support for database-less applications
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

### Automatic database reset

Before every scenario the library looks for `bdd-cucumber-gherkin-lib/src/test/resources/database/reset_database.xml`.
If present, this [Liquibase](https://www.liquibase.org) file is executed to reset the database state (truncate, delete, re-insert fixtures, etc.).

### Troubleshooting: H2 connection closed

If you use H2 in-memory databases, the Liquibase executor may fail with a "connection closed" error.
Fix it by keeping the connection open:

`application.properties`:
```properties
cucumberTest.liquibase.closeConnection=false
```

`application.yaml`:
```yaml
cucumberTest:
  liquibase:
    closeConnection: false
```

The default value is `false` (connection is not closed).

For database step sentences, see [[Common — Database|Steps-Common-Database]].
