# Installation

The library is published to Maven Central under `io.github.ragin-lundf`.

Check the [latest version](https://central.sonatype.com/artifact/io.github.ragin-lundf/bdd-cucumber-gherkin-lib) before pinning.

> **Since 4.0.0 Spring Boot 4.2 or later is required** — see [Upgrading from 3.x to 4.0.0](Upgrading#upgrading-from-3x-to-400).
> jUnit 6.1 or later is required since 3.12.0; Spring Boot 4.2 manages it — see [jUnit 6.1 and Cucumber 8](Upgrading#junit-61-and-cucumber-8-3120).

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

## Upgrading

Version notes, breaking changes and migration steps are on [Upgrading](Upgrading).
To extend the library (own glue, own HTTP client, `RestExecutor`), see [Extending](Extending).
