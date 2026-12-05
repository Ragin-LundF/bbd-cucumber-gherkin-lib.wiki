# Installation

The library is published to Maven Central under `io.github.ragin-lundf`.

Check the [latest version](https://central.sonatype.com/artifact/io.github.ragin-lundf/bdd-cucumber-gherkin-lib) before pinning.

> **Since 4.0.0 Spring Boot 4.2 or later is required** — see [Upgrading from 3.x to 4.0.0](#upgrading-from-3x-to-400).
> jUnit 6.1 or later is required since 3.12.0; Spring Boot 4.2 manages it — see [jUnit 6.1 and Cucumber 8](#junit-61-and-cucumber-8).

## Single artifact

### Maven
```xml
<dependency>
    <groupId>io.github.ragin-lundf</groupId>
    <artifactId>bdd-cucumber-gherkin-lib</artifactId>
    <version>${version.bdd-cucumber-gherkin-lib}</version>
    <scope>test</scope>
</dependency>
```

### Gradle (Groovy DSL)
```groovy
dependencies {
    testImplementation "io.github.ragin-lundf:bdd-cucumber-gherkin-lib:${version}"
}
```

### Gradle (Kotlin DSL)
```kotlin
dependencies {
    testImplementation("io.github.ragin-lundf:bdd-cucumber-gherkin-lib:${version}")
}
```

## BOM (Bill of Materials)

Use the BOM to align all `bdd-cucumber-gherkin-lib` artifact versions in one place:

### Maven
```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.github.ragin-lundf</groupId>
            <artifactId>bdd-cucumber-gherkin-lib-bom</artifactId>
            <version>${version.bdd-cucumber-gherkin-lib}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>io.github.ragin-lundf</groupId>
        <artifactId>bdd-cucumber-gherkin-lib</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Gradle (Kotlin DSL)
```kotlin
dependencies {
    testImplementation(platform("io.github.ragin-lundf:bdd-cucumber-gherkin-lib-bom:${version}"))
    testImplementation("io.github.ragin-lundf:bdd-cucumber-gherkin-lib")
}
```

## Modular artifacts

If you only need REST testing without database support:

```xml
<dependency>
    <groupId>io.github.ragin-lundf</groupId>
    <artifactId>bdd-cucumber-gherkin-lib-rest</artifactId>
    <version>${version.bdd-cucumber-gherkin-lib}</version>
    <scope>test</scope>
</dependency>
```

For database-only:

```xml
<dependency>
    <groupId>io.github.ragin-lundf</groupId>
    <artifactId>bdd-cucumber-gherkin-lib-db</artifactId>
    <version>${version.bdd-cucumber-gherkin-lib}</version>
    <scope>test</scope>
</dependency>
```

For the security scan (in addition to REST):

```xml
<dependency>
    <groupId>io.github.ragin-lundf</groupId>
    <artifactId>bdd-cucumber-gherkin-lib-security</artifactId>
    <version>${version.bdd-cucumber-gherkin-lib}</version>
    <scope>test</scope>
</dependency>
```

For a project that does **not** use Cucumber, the same scan is available without any Cucumber or
Spring dependency:

```xml
<dependency>
    <groupId>io.github.ragin-lundf</groupId>
    <artifactId>bdd-cucumber-gherkin-lib-security-core</artifactId>
    <version>${version.bdd-cucumber-gherkin-lib}</version>
    <scope>test</scope>
</dependency>
```

For the CVE scan of the dependencies (new in 3.11.0), independent of the security scan above:

```xml
<dependency>
    <groupId>io.github.ragin-lundf</groupId>
    <artifactId>bdd-cucumber-gherkin-lib-security-cve</artifactId>
    <version>${version.bdd-cucumber-gherkin-lib}</version>
    <scope>test</scope>
</dependency>
```

Without Cucumber, use `bdd-cucumber-gherkin-lib-security-cve-core` instead.

> **Note:** `bdd-cucumber-gherkin-lib-security` is deliberately **not** part of the
> `bdd-cucumber-gherkin-lib` bundle — it needs Docker and is only useful for the runner that
> executes the scan. See [Security Scan (DAST)](Security-Scan) for the setup.

> **Note:** `bdd-cucumber-gherkin-lib-security-core` (new in 3.10.0) comes in transitively with
> `bdd-cucumber-gherkin-lib-security`, so a Cucumber project never adds it explicitly. Add it alone
> only to drive the scan from a plain jUnit suite — see
> [Security Scan without Cucumber](Security-Scan-Core).

> **Note:** `bdd-cucumber-gherkin-lib-security-cve` is not part of the bundle either — it needs
> Docker. `bdd-cucumber-gherkin-lib-security-cve-core` comes in transitively with it and has no
> Cucumber or Spring dependency. Both are managed by the BOM. See
> [CVE Scan of the Dependencies](CVE-Scan) and [CVE Scan without Cucumber](CVE-Scan-Core).

> **Note:** Cucumber is pulled in through the Cucumber BOM. If you pin Cucumber artifacts
> individually, add `io.cucumber:cucumber-pretty-formatter` — the library's report formatter needs
> it. See [Reporting](Reporting).

## jUnit 6.1 and Cucumber 8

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

## Upgrading

> **Note:** If you subclass the library's glue or hook classes, check the
> [CHANGELOG](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/blob/main/CHANGELOG.md) before
> upgrading.

### Upgrading from 3.x to 4.0.0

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

#### Custom glue classes that extend the REST glue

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

#### Custom `SecurityScanHooks`

If you extend or construct `SecurityScanHooks` yourself: the parameters `bddProperties: BddProperties`
and `restTemplate: TestRestTemplate` are replaced by `restClient: BddRestClient`.

#### Replacing the HTTP client

To customize the client (interceptors, message converters, ...), define your own bean of type
`BddRestClient`. The library's bean is only created when none exists.

The full guide is in
[MIGRATION.md](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/blob/main/MIGRATION.md).
