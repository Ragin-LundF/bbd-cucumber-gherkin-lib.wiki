# Security Scan without Cucumber

> **3.16.0:** `ScannerProperties.maxRequestBodySize`, `maxResponseBodySize` and `containerLogMaxSize`
> cap what ZAP writes to disk — see [Security Scan — Disk usage](Security-Scan#disk-usage).
>
> **3.15.0:** `ReportProperties.includeSuppressedAlerts` lists the suppressed alerts in the reports;
> ZAP's database recovery log is off by default (`ScannerProperties.databaseRecoveryLog`).
>
> **3.14.1 (breaking):** `ReportProperties.templates` replaces `template` and `fileName`, and
> `SecurityScanner.storeReport` takes the template — see [Reports](#reports).
>
> **3.13.0:** `AlertProperties.alertFilter` takes ZAP alert filters — see [Configuration](#configuration).
>
> **3.12.0:** the browser based scan rules are off by default (`ScannerProperties.browserEnabled`).
>
> **3.11.0:** pass the report directory to `ReportProperties` — this module reads no system
> properties, see [Scan session](#scan-session).
>
> **Added in 3.10.0** — module `bdd-cucumber-gherkin-lib-security-core`.

The same DAST (dynamic application security testing) scan as [Security Scan (DAST)](Security-Scan),
driven from a plain jUnit suite instead of from Cucumber.

This module holds the parts that do not need Cucumber: the `SecurityScanner` abstraction, the scan
orchestration, the finding gate, the configuration objects, the Testcontainers based
[OWASP ZAP](https://www.zaproxy.org/) implementation, and the two entry points a jUnit suite uses —
a scan session and a jUnit 5 extension.

It depends on **no Cucumber, no Spring, no Spring Boot and on no other module of this library**, so
a project on a different Spring Boot generation — or on no Spring at all — can create the objects
and load the configuration itself.

> **Using the Gherkin sentences? Nothing to do here.** `bdd-cucumber-gherkin-lib-security` pulls
> this module in transitively; the sentences, tags, properties and beans are unchanged. See
> [Security Scan (DAST)](Security-Scan).

* [Prerequisites](#prerequisites)
* [Dependency](#dependency)
* [How a scan runs](#how-a-scan-runs)
* [Scan session](#scan-session)
* [jUnit 5 extension](#junit-5-extension)
* [Configuration](#configuration)
* [Granular operations](#granular-operations)
* [Replacing the scanner](#replacing-the-scanner)
* [Architecture](#architecture)
* [Notes and caveats](#notes-and-caveats)

## Prerequisites

- Docker — Testcontainers pulls the scanner image.
- JDK 25 — the published class files target the toolchain of this repository.
- The scan JVM **must** be started with these two system properties:

```groovy
tasks.register('securityScan', Test) {
    // REQUIRED. ZAP serves the proxy and its own REST API on one port and tells them apart by the
    // Host header; without these the JDK strips it and every API call fails in a way that is hard to read.
    systemProperty 'sun.net.http.allowRestrictedHeaders', 'true'
    systemProperty 'jdk.httpclient.allowRestrictedHeaders', 'host'
}
```

## Dependency

### Gradle (Groovy DSL)
```groovy
dependencies {
    testImplementation "io.github.ragin-lundf:bdd-cucumber-gherkin-lib-security-core:${version}"
}
```

### Gradle (Kotlin DSL)
```kotlin
dependencies {
    testImplementation("io.github.ragin-lundf:bdd-cucumber-gherkin-lib-security-core:${version}")
}
```

### Maven
```xml
<dependency>
    <groupId>io.github.ragin-lundf</groupId>
    <artifactId>bdd-cucumber-gherkin-lib-security-core</artifactId>
    <version>${version.bdd-cucumber-gherkin-lib}</version>
    <scope>test</scope>
</dependency>
```

Published dependencies: Jackson 3 `jackson-databind`, Testcontainers and kotlin-logging.
`junit-jupiter-api` is `compileOnly` and is **not** published, so the
[jUnit 5 extension](#junit-5-extension) runs against whatever jUnit version the project already
has.

## How a scan runs

1. Start the scanner and expose the host ports of the application under test to it.
2. Route the HTTP client of the tests through the proxy the scanner hands back, so every request is
   recorded.
3. Run the tests that produce the traffic.
4. Attack that traffic, write the report and fail on findings at or above a given risk.

The proxy history is the attack surface: the scan can only test the endpoints the tests actually
called. Endpoints no test touches are added by importing an API definition
(`cucumbertest.security.api.definition-urls`, or `SecurityScan.importApiDefinition`).

## Scan session

`SecurityScanSession` is the whole lifecycle in one object:

```kotlin
val properties = SecurityScanProperties(
    enabled = true,
    // hand the report directory over - nothing in this module reads system properties
    report = ReportProperties(
        outputDir = "build/reports/security",
        // optional, this is the default: the library's own all-in-one HTML plus ZAP's XML
        templates = listOf(
            ReportTemplateProperties(template = ReportProperties.OWN_HTML_TEMPLATE, fileName = "security-report.html"),
            ReportTemplateProperties(template = "traditional-xml", fileName = "security-report.xml")
        )
    )
)

SecurityScanSession(properties, ZapSecurityScanner.create(properties)).use { session ->
    val proxy = session.start(hostPorts = setOf(port))

    // route the HTTP client of the tests through proxy.host:proxy.port, then run the traffic

    session.scanAndVerify(maxDuration = Duration.ofMinutes(30), failFrom = SecurityRisk.MEDIUM)
}
```

This module reads no system properties: a `-Dcucumbertest.security.report.output-dir=…` has no
effect here, the directory is whatever `ReportProperties.outputDir` says (default `.`). With Spring
Boot and the [binding below](#configuration), the property in the `application.yaml` — or a system
property of the same name — sets it.

`close()` stops the scanner, so `use` (Kotlin) or try-with-resources (Java) is enough to clean up
even when the gate fails the build.

`start(hostPorts)` is idempotent and returns the `ProxyEndpoint` (`host`, `port`) the test's HTTP
client has to be pointed at. When a recording is configured via `recording.replay-from`, it is
imported here instead — see [Replay mode](Security-Scan#replay-mode).

The scanner is a **required** argument rather than a default, so no class outside the `zap` package
names a product. `ZapSecurityScanner.create(properties)` builds the stack that ships with the
library.

`maxDuration` and `failFrom` are parameters rather than configuration properties on purpose, so no
profile can silently weaken the gate — the same rule the Gherkin sentence follows.

## jUnit 5 extension

`SecurityScanExtension` wraps the same session around a test class:

```kotlin
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
class ApiSecurityTests {
    @RegisterExtension
    val securityScan = SecurityScanExtension(
        properties = properties,
        scanner = ZapSecurityScanner.create(properties),
        maxDuration = Duration.ofMinutes(30),
        failFrom = SecurityRisk.MEDIUM,
        hostPorts = Supplier { setOf(port) }
    )
}
```

The scanner starts before the first test, the scan and the gate run after the last one, and the
scanner is stopped in either case. `securityScan.proxy` is the endpoint to point the test's HTTP
client at; it is `null` while the scan is disabled or not started yet.

`hostPorts` is resolved in `beforeAll` rather than at construction, so a port the server only
assigns while the context starts can still be supplied. Because of that:

| Port | Registration |
|------|--------------|
| Randomly assigned | **Non static** `@RegisterExtension` field on a `@TestInstance(PER_CLASS)` class — class level callbacks still fire there. |
| Fixed | Set `target.port` on the properties, register the extension statically and leave `hostPorts` out. |

When `hostPorts` is omitted, every port the configuration names (`target.port` plus
`target.exposed-ports`) is used.

While `properties.enabled` is `false` — the default — the extension does nothing, so it can stay on
a test class that also runs outside the security profile.

## Configuration

`SecurityScanProperties` is a plain data class with defaults for everything; the binding annotation
deliberately lives with whoever creates the bean. Build it directly:

```kotlin
val properties = SecurityScanProperties(
    enabled = true,
    target = TargetProperties(port = 8080, exposedPorts = listOf(8080, 8081)),
    alerts = AlertProperties(
        ignoredRuleIds = setOf("40042"),
        // fields of the ZAP Automation Framework 'alertFilter' job
        alertFilter = listOf(
            AlertFilterProperties(ruleId = "10038", url = ".*/actuator/.*", urlRegex = true, methods = listOf("GET"))
        )
    ),
    // also list the suppressed alerts in the reports; the gate ignores them either way
    report = ReportProperties(includeSuppressedAlerts = true),
    // ZAP's session recovery log is off by default; true restores ZAP's own default.
    // The body sizes (bytes) and the Docker log cap are optional, see Security Scan - Disk usage
    scanner = ScannerProperties(
        databaseRecoveryLog = false,
        maxRequestBodySize = 65536,
        maxResponseBodySize = 65536,
        containerLogMaxSize = "50m"
    )
)
```

The fields of `AlertFilterProperties` and how the gate treats a changed risk are described in
[Security Scan — Alert filters](Security-Scan#alert-filters); the property names there are the
kebab-case form of the constructor parameters.

Every constructor carries `@JvmOverloads`, so Java gets a no-argument constructor and the trailing
defaults:

```java
SecurityScanProperties properties = new SecurityScanProperties();
```

To read the values from an `application.yaml` under `cucumbertest.security` in a Spring Boot
project, bind them yourself. This works on any Spring Boot generation and needs no annotation on the
type:

```kotlin
@Bean
fun securityScanProperties(environment: Environment): SecurityScanProperties {
    return Binder.get(environment)
        .bind(SecurityScanProperties.PREFIX, SecurityScanProperties::class.java)
        .orElseGet { SecurityScanProperties() }
}
```

`SecurityScanProperties.PREFIX` is `cucumbertest.security`. The full property table is in
[Security Scan — Configuration reference](Security-Scan#configuration-reference); the keys are the
same, because both modules bind the same type.

## Granular operations

`session.scan` exposes the individual steps, for a suite that needs a different order or wants to
opt out of a single part:

| Method | Purpose |
|--------|---------|
| `importApiDefinition(url)` / `importApiDefinitions()` | Import an OpenAPI definition, so endpoints no test touched are attacked too. |
| `importRecording()` | Seed the scanner from a previously exported recording. |
| `runScan(maxDuration)` | Attack every target and wait for the analysis to catch up. |
| `awaitAnalysis()` | Wait for the passive analysis on its own. |
| `relevantAlerts()` | The findings after ignore list and confidence threshold. |
| `verifyAlerts(failFrom)` | The gate on its own. |
| `storeReports(outputDir)` | Write every report of `report.templates`; `outputDir` defaults to `report.outputDir`. Since 3.14.1. |
| `storeReport(template, destination)` | Write one report with any template. Since 3.14.1 the template is a parameter. |
| `exportRecording(destination)` | Write the HAR recording. |
| `scanAndVerify(maxDuration, failFrom)` | All of the above in the default order. |

The failure message lists every blocking finding with risk, confidence, rule id, method, URL and —
when the scanner reports one — the parameter that triggered it.

Risk and confidence levels, in order: `INFORMATIONAL` < `LOW` < `MEDIUM` < `HIGH`.

## Reports

> **Changed in 3.14.1** — `templates` replaces `template` and `fileName`.

`ReportProperties.templates` is the list of reports written after the scan, each a
`ReportTemplateProperties(template, fileName)` below `outputDir`:

```kotlin
val report = ReportProperties(
    outputDir = "build/reports/security",
    templates = listOf(
        ReportTemplateProperties(template = ReportProperties.OWN_HTML_TEMPLATE, fileName = "security-report.html"),
        ReportTemplateProperties(template = "traditional-xml", fileName = "security-report.xml"),
        ReportTemplateProperties(template = "traditional-html-plus", fileName = "security-report-zap.html")
    )
)
```

- `ReportProperties.OWN_HTML_TEMPLATE` (`bdd-modern-plus`) is the library's own all-in-one HTML report,
  rendered from ZAP's `traditional-json-plus`. Every other name is passed to the scanner as is — for
  ZAP any of its [report templates](https://www.zaproxy.org/docs/desktop/addons/report-generation/templates/).
- The default is `bdd-modern-plus` → `security-report.html` plus `traditional-xml` → `security-report.xml`.
- A blank `template` or `fileName` fails in the constructor.
- `includeSuppressedAlerts = true` (since 3.15.0) also lists the alerts that the alert filters or
  ignored rules marked as false positive, in every report; the gate ignores them either way.
- `scanAndVerify` and `storeReports()` attempt every report, then rethrow the first failure with the
  later ones attached as suppressed.

The report content and a Jenkins setup are described in [Security Scan — Reports](Security-Scan#reports).

Migration from 3.13.0:

```kotlin
// before
ReportProperties(outputDir = "build/reports/security", template = "traditional-html-plus", fileName = "security-report.html")
// after
ReportProperties(
    outputDir = "build/reports/security",
    templates = listOf(ReportTemplateProperties(template = "traditional-html-plus", fileName = "security-report.html"))
)
```

## Replacing the scanner

Implement `SecurityScanner` and pass your own instance to the session or the extension:

```kotlin
SecurityScanSession(properties, MyOtherScanner(/* … */)).use { session -> /* … */ }
```

Since 3.14.1 the scanner writes one report per call and gets the template:
`storeReport(template: String, destination: Path)`. The template name means something only to the
scanner, like the image name does.

Nothing else changes — no configuration, no test code. `ZapSecurityScanner.create(properties)` is
the one place a non-Spring project names a product.

## Architecture

```
  SecurityScanExtension ─────────┐   jUnit entry point (….security.junit)
  SecurityScanSession ───────────┤
  SecurityScan       ────────────┤   scanner independent
  SecurityAlertGate  ────────────┘   (com.ragin.bdd.cucumber.security)
            │
            │ SecurityScanner (interface = the seam)
            ▼
  ZapSecurityScanner ────────────┐
  ZapContainer                   │   product specific
  ZapApiClient                   │   (….security.zap)
                          ───────┘

  SecurityAlert, SecurityRisk, ProxyEndpoint      (….security.models)
  SecurityScanProperties + one type per group     (….security.config)
```

| Class                                                | Responsibility                                                                   |
|------------------------------------------------------|----------------------------------------------------------------------------------|
| `SecurityScanExtension`                              | jUnit 5 lifecycle around a test class.                                           |
| `SecurityScanSession`                                | Start, hand out the proxy, scan, gate, stop.                                     |
| `SecurityScan`                                       | Orchestration — what to attack and in which order.                               |
| `SecurityAlertGate`                                  | The verdict — ignore list, confidence threshold, risk threshold, failure message. |
| `SecurityScanner`                                    | The seam every implementation has to satisfy.                                    |
| `ZapSecurityScanner`, `ZapContainer`, `ZapApiClient` | The only classes that know ZAP exists.                                           |

An application usually listens on more than one port (public, intranet, applications) and scanners
keep a separate tree per `host:port`, so both the scan and the alert query run **per base URL**.
Filtering on a single one would silently drop findings on the others.

## Notes and caveats

- Automated scanners produce false positives. Every finding has to be checked manually; use
  `alerts.ignored-rule-ids` for the ones you have assessed and accepted, with a comment saying why.
  Since 3.11.0 ignored rules are dropped by the gate **and** left out of the report (ZAP marks them
  as false positive through the `alertFilters` add-on, which `zap-stable` bundles; without it a
  warning is logged and only the report still lists them). Since 3.13.0 `alerts.alert-filter`
  narrows this down to a url, parameter, attack, evidence or HTTP methods, or sets another risk;
  its fields are those of the ZAP Automation Framework `alertFilter` job. A filter that ZAP rejects
  fails the start of the scan. Since 3.15.0 `ReportProperties.includeSuppressedAlerts` lists the
  suppressed alerts in the reports for a review.
- Since 3.12.0 the browser based scan rules (ZAP `40026`, DOM based XSS) are disabled, because a
  REST API has no DOM. `scanner.browser-enabled = true` restores the previous behavior.
- Since 3.11.0 the ZAP API client is pinned to HTTP/1.1. Over HTTP/2 the `Host: zap` header got lost
  after the first call and the scan failed with `Unrecognized token 'ZAP'`.
- A floating image tag means two builds of the same commit can report different findings. Pin
  `scanner.image` when a run has to be reproducible.
- The scan only covers what the proxy recorded. Growing the test suite grows the attack surface.
- Testcontainers is published at the version this repository builds against. A project whose own
  dependency management pins an older Testcontainers should check that resolution, or keep the
  newer one.
