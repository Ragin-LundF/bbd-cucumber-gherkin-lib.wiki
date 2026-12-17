# Upgrading

What to change when you move to a new version. The full list of changes is in the
[CHANGELOG](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/blob/main/CHANGELOG.md).

* [Upgrading from 4.0.x to 4.1.0](#upgrading-from-40x-to-410)
* [Upgrading from 3.x to 4.0.0](#upgrading-from-3x-to-400)
* [jUnit 6.1 and Cucumber 8 (3.12.0)](#junit-61-and-cucumber-8-3120)
* Security scan: [version notes](Security-Scan-Changes)

> **Note:** If you subclass the library's glue or hook classes, check the [CHANGELOG](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/blob/main/CHANGELOG.md) before
> upgrading.

## Upgrading from 4.0.x to 4.1.0

**Feature files and step sentences are unchanged.** New features: see [What's new in 4.1.0](Home#whats-new-in-410).

### Breaking changes

- `ScenarioStateContext.setJsonPathOptions(list)` is removed. Use `addJsonIgnoringExtraFields()`,
  `addJsonIgnoringExtraArrayElements()` or `addJsonIgnoringArrayOrder()`.
- `DatabaseExecutorService.closeConnection` and the property `cucumberTest.liquibase.closeConnection`
  are removed. The flag had no effect; remove it from your configuration.

### Behaviour changes

- A request that fails without a response (connection refused, timeout) no longer keeps the response of
  the previous request. Checks after it fail with `No response received`.
- A poll request that never matches no longer waits one more interval after its last attempt; the
  report shows the real number of attempts.
- The shared `BddRestClient` is built on first use and only rebuilt when the proxy changes, so
  connections are reused across scenarios.
- `BaseRESTExecutionGlue` has a new `protected final fun executePollRequestUntilResponseIsEqual`.
  An own glue function with this name no longer compiles: rename it or
  [call the one of the base class](Steps-When-Polling#poll-from-your-own-glue).
- `${KEY}` in request and expected response bodies is now replaced by the context value of `KEY` —
  see [Context placeholders](Concepts#context-placeholders-in-strings). Other `${...}` texts such as
  `${json-unit.ignore}` stay unchanged.
- `BddProperties.copy(...)`, `BddProperties.SSL.copy(...)` and `BddProperties.Service.copy(...)` have a
  new JVM signature. Code that calls `copy(...)` must be recompiled; the source stays the same.

Details: [CHANGELOG — Release 4.1.0](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/blob/main/CHANGELOG.md).

## Upgrading from 3.x to 4.0.0

4.0.0 requires **Spring Boot 4.2** or later. Spring Boot 4.2 deprecated `TestRestTemplate` (removal in
4.4) and Spring Framework 7.1 deprecated `RestTemplate` with its error handlers, so the library sends
its HTTP requests with Spring's `RestClient` now. **Feature files, step sentences and the
`cucumberTest.*` configuration are unchanged.**

1. **Raise Spring Boot to 4.2.0 or later.** It manages jUnit 6.1, so a jUnit version override added
   for 3.12.0 can be removed.
2. **Remove `@AutoConfigureTestRestTemplate`** from the `@CucumberContextConfiguration` class
   (recommended). The library registers its REST client (`BddRestClient`) by auto-configuration.
   Keeping the annotation does no harm until Spring Boot 4.4, but the library does not use it. If your
   own code no longer uses `org.springframework.boot:spring-boot-resttestclient`, drop that dependency
   too.

   ```kotlin
   @CucumberContextConfiguration
   @ContextConfiguration(classes = [Application::class, BddJsonUtils::class], loader = SpringBootContextLoader::class)
   @ConfigurationPropertiesScan("com.ragin.bdd.cucumber.config")
   @SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
   // @AutoConfigureTestRestTemplate   <- remove
   class CreateContextHooks {
       @Before
       fun springDummyForConfiguration() = Unit
   }
   ```

Nothing else is needed for the standard setup. The rest only applies if you extend the library.

### Custom glue classes that extend the REST glue

Relevant if you extend `BaseRESTExecutionGlue`, `WhenRESTExecutionGlue` or `WhenRESTManipulationGlue`:

| 3.x | 4.0.0 |
|-----|-------|
| constructor parameter `restTemplate: TestRestTemplate` | `restClient: BddRestClient` (`com.ragin.bdd.cucumber.rest.httpclient`) |
| property `restTemplate` | `restClient`; the Spring `RestClient` itself is `restClient.client` |
| `restTemplate.restTemplate.requestFactory = ...` | `restClient.rebuild()` (new client with the current proxy/SSL settings) |
| `restTemplate.exchange(url, method, HttpEntity(body, headers), String::class.java)` | `exchange(httpMethod = method, url = url, headers = headers, body = body)` |
| protected property `clientHttpRequestFactory` | removed; use `ClientHttpRequestFactory(bddProperties).createRequestFactory()` if needed |

```kotlin
// 3.x
class MyGlue(jsonUtils: BddJsonUtils, bddProperties: BddProperties, restTemplate: TestRestTemplate) :
    BaseRESTExecutionGlue(jsonUtils = jsonUtils, bddProperties = bddProperties, restTemplate = restTemplate)

// 4.0.0
class MyGlue(jsonUtils: BddJsonUtils, bddProperties: BddProperties, restClient: BddRestClient) :
    BaseRESTExecutionGlue(jsonUtils = jsonUtils, bddProperties = bddProperties, restClient = restClient)
```

`exchange(...)` returns the response with any status as a `ResponseEntity<String>`. A 4xx or 5xx no
longer throws `HttpServerErrorException`; the steps check the status.

Since 4.1.0 own glue can poll through `executePollRequestUntilResponseIsEqual` — see
[Poll from your own glue](Steps-When-Polling#poll-from-your-own-glue). More on own glue:
[Extending](Extending).

### Custom `SecurityScanHooks`

If you extend or construct `SecurityScanHooks` yourself: the parameters `bddProperties: BddProperties`
and `restTemplate: TestRestTemplate` are replaced by `restClient: BddRestClient`.

### Replacing the HTTP client

To customize the client (interceptors, message converters, ...), define your own bean of type
`BddRestClient`. The library's bean is only created when none exists. Since 4.1.0 a subclass can
override `customize(...)` instead — see [Extending — Configure the HTTP client](Extending#configure-the-http-client).

The full guide is in
[MIGRATION.md](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/blob/main/MIGRATION.md).

## jUnit 6.1 and Cucumber 8 (3.12.0)

Since 3.12.0 the library is built on Cucumber 8.

### jUnit 6.1 is required

Cucumber 8 is built against jUnit 6.1 (e.g. `ParallelHierarchicalTestExecutorServiceFactory`).
Spring Boot 4.2 (required since 4.0.0) manages jUnit 6.1.3, so nothing has to be done with 4.0.0.

With 3.12.0 to 3.18.0 on Spring Boot 4.1.x, which still manages jUnit 6.0.x, the Cucumber engine
fails when the test run starts, so the project has to raise the jUnit version itself:

```groovy
// build.gradle, with the io.spring.dependency-management plugin
ext["junit-jupiter.version"] = "6.1.3"
```

```kotlin
// build.gradle.kts, without the plugin
testImplementation(platform("org.junit:junit-bom:6.1.3"))
```

### Other changes of Cucumber 8 that can affect a project

- **Nullability is declared with [JSpecify](https://jspecify.dev/).** Kotlin now sees the cells of
  `DataTable.asLists()`, `asMap()` and similar as nullable. Own glue code that treats them as
  non-null gets compile errors or warnings. An empty cell in a feature file is `null`.
- **Classes not designed for extension are `final` now** and utility classes can no longer be
  instantiated. Projects that extend Cucumber classes (plugins, formatters) have to switch to
  composition.
- **Jackson is an opt-in dependency of `cucumber-core`.** The `json`, `message` and `html` plugins
  need it at runtime. This library brings `jackson-databind` 3.x, so nothing changes as long as it
  is not excluded.
- **Plugin exceptions are no longer suppressed**, so a plugin that failed silently before fails the
  run now.
- Partial matches with `cucumber.filter.name` are aligned with the other Cucumber implementations.
- Baseline is Java 17.

### Deprecated and removed Cucumber modules

- Deprecated for removal: `cucumber-junit` (jUnit 4 runner) and `cucumber-testng`. Use
  `cucumber-junit-platform-engine` with `@Suite` runners, as this library does.
- Removed: `cucumber-openejb` (use `cucumber-jakarta-openejb`), `cucumber-cdi2` (use
  `cucumber-jakarta-cdi`) and `cucumber-deltaspike` (no replacement).

### Glue classes must survive `getDeclaringClass()`

Cucumber 8 inspects every class of a glue package with `getDeclaringClass()` to print hints about
the glue configuration. Kotlin can generate classes that the JVM rejects there, which aborts the
whole run with `IncompatibleClassChangeError: ... disagree on InnerClasses attribute`. A known
trigger is a reified inline function that creates an anonymous object inside a lambda, e.g.
`runCatching { restTemplate.exchange<String>(...) }`. The library glue no longer does this. Own glue
classes of a project can hit the same error; use a non-reified variant there, e.g. the
`exchange(httpMethod = ..., url = ..., headers = ..., body = ...)` of `BaseRESTExecutionGlue` (since 4.0.0).
