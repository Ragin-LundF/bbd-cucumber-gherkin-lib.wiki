# Security Scan (DAST)

> **Added in 3.9.0** — module `bdd-cucumber-gherkin-lib-security`.
> **Split in 3.10.0** into this module and `bdd-cucumber-gherkin-lib-security-core`.
> **A project that uses the sentences needs no change** — see [The two modules](#the-two-modules).
> **3.11.0:** the report directory comes from the profile, ignored rules are left out of the report,
> and the `Unrecognized token 'ZAP'` failure is fixed — see [Changes in 3.11.0](#changes-in-3110).
> **3.12.0:** the browser based scan rules are off by default — see [Changes in 3.12.0](#changes-in-3120).
> **3.13.0:** `alerts.alert-filter` changes the risk of single alerts — see [Alert filters](#alert-filters).
> **3.14.1 (breaking):** `report.templates` replaces `report.template` and `report.file-name`; the
> default is the library's own `bdd-modern-plus` HTML plus `traditional-xml` — see [Reports](#reports)
> and [Changes in 3.14.1](#changes-in-3141).
> **3.15.0:** `report.include-suppressed-alerts` lists the suppressed alerts in the reports; ZAP's
> database recovery log is off by default — see [Changes in 3.15.0](#changes-in-3150).
> **3.16.0:** three opt-in `scanner` properties cap what ZAP writes to disk — see [Disk usage](#disk-usage).

Looking for known vulnerabilities in the **libraries** rather than in the running application? That
is the [CVE Scan of the Dependencies](CVE-Scan), a separate module.

Dynamic application security testing driven from the Cucumber suite that already exists.

The module starts a security scanner in a container, routes the whole BDD run through its HTTP
proxy, and then attacks the application using the recorded traffic as the seed. Findings above a
risk the feature file states itself fail the build.

The current implementation is [OWASP ZAP](https://www.zaproxy.org/), but **nothing a project
writes names a product** — the profile, the tags, the properties and the Gherkin sentences are all
`security*`, so replacing the scanner costs one bean and no test changes.

* [The two modules](#the-two-modules)
* [How it works](#how-it-works)
* [Prerequisites](#prerequisites)
* [Setup](#setup)
    * [1. Dependency](#1-dependency)
    * [2. Cucumber glue](#2-cucumber-glue)
    * [3. Spring profile](#3-spring-profile)
    * [4. Gradle task and runner](#4-gradle-task-and-runner)
    * [5. Scan feature file](#5-scan-feature-file)
* [Configuration reference](#configuration-reference)
    * [Reports](#reports)
    * [Alert filters](#alert-filters)
* [Sentences](#sentences)
* [Replay mode](#replay-mode)
* [Replacing the scanner](#replacing-the-scanner)
* [Architecture](#architecture)
* [Upgrading from 3.9.0](#upgrading-from-390)
* [Changes in 3.11.0](#changes-in-3110)
* [Changes in 3.12.0](#changes-in-3120)
* [Changes in 3.14.1](#changes-in-3141)
* [Changes in 3.15.0](#changes-in-3150)
* [Disk usage](#disk-usage)
* [Management port](#management-port)
* [Notes and caveats](#notes-and-caveats)

## The two modules

Since 3.10.0 the scan is published as two artifacts.

| Artifact | Contains | Depends on |
|----------|----------|------------|
| `bdd-cucumber-gherkin-lib-security-core` | `SecurityScanner` abstraction, scan orchestration, finding gate, configuration objects, the Testcontainers based OWASP ZAP implementation, and the entry points a plain jUnit suite needs. | Jackson, Testcontainers, kotlin-logging. **No Spring, no Cucumber, no other module of this library.** |
| `bdd-cucumber-gherkin-lib-security` | The Gherkin sentences, the lifecycle hooks and the Spring Boot auto-configuration on top of it. | the core module (transitively), plus the REST and core modules of this library. |

**Nothing changes for a project that uses the Gherkin sentences.** The core module comes in
transitively, and the sentences, tags, properties and beans are unchanged. This page is still the
whole setup.

The split exists so a project that does **not** run Cucumber — or runs on a different Spring Boot
generation — can drive the same scan from a plain jUnit suite, through a scan session or a jUnit 5
extension: see [Security Scan without Cucumber](Security-Scan-Core).

## How it works

1. A `@Before` hook starts the scanner container once per JVM and exposes the host ports of the
   application under test to it (Testcontainers `exposeHostPorts`).
2. The same hook points the HTTP client of the library at the scanner's proxy, so **every** request
   the functional scenarios make is recorded.
3. The normal Cucumber scenarios run and produce the traffic.
4. A final scenario runs the active scan against that traffic, writes the report and fails on
   findings.

The proxy history is the attack surface: a scan can only test the endpoints the scenarios actually
called. Endpoints no scenario touches can be added by importing an OpenAPI definition — see
`cucumbertest.security.api.definition-urls`.

## Prerequisites

- Docker — Testcontainers pulls the scanner image.
- The REST module and `bdd-cucumber-gherkin-lib-security-core` — `bdd-cucumber-gherkin-lib-security`
  depends on both transitively, so neither is added by hand.

## Setup

Integration is **one test dependency plus configuration** — no Java/Kotlin code is required in the
consuming project.

### 1. Dependency

The module is deliberately **not** part of the `bdd-cucumber-gherkin-lib` bundle: it needs Docker
and is only useful for the runner that executes the scan. Add it explicitly.

#### Gradle (Groovy DSL)
```groovy
dependencies {
    testImplementation "io.github.ragin-lundf:bdd-cucumber-gherkin-lib-security:${version}"
}
```

#### Gradle (Kotlin DSL)
```kotlin
dependencies {
    testImplementation("io.github.ragin-lundf:bdd-cucumber-gherkin-lib-security:${version}")
}
```

#### Maven
```xml
<dependency>
    <groupId>io.github.ragin-lundf</groupId>
    <artifactId>bdd-cucumber-gherkin-lib-security</artifactId>
    <version>${version.bdd-cucumber-gherkin-lib}</version>
    <scope>test</scope>
</dependency>
```

The beans register themselves through Spring auto-configuration
(`configuration.com.ragin.bdd.cucumber.security.SecurityScanBeanConfig`). The
`@CucumberContextConfiguration` class stays untouched.

Because every step and hook is a no-op while `cucumbertest.security.enabled` is `false` (the
default), the dependency can stay on the test classpath of the regular Cucumber run.

### 2. Cucumber glue

Add the glue of this module to the runner that executes the scan:

```kotlin
@ConfigurationParameter(
    key = Constants.GLUE_PROPERTY_NAME,
    value = BddLibConfigConstants.GLUE_PROPERTY_VALUES_REST +
        BddLibConfigConstants.Base.COMMA +
        BddLibConfigConstants.GLUE_PROPERTY_VALUES_SECURITY
)
```

`GLUE_PROPERTY_VALUES_SECURITY` expands to `com.ragin.bdd.cucumber.security.hooks,
com.ragin.bdd.cucumber.security.glue`. It is not folded into the REST or database values on
purpose — a project adds it only for the scan runner. See [Configuration](Configuration#support-junit-5)
for the other glue constants.

### 3. Spring profile

Create a profile for the scan, e.g. `application-cucumberSecurity.yaml`. The application under test
runs in the test JVM on the host while the scanner runs in a container, so **every URL the tests
build has to use the Testcontainers host alias** — otherwise the scanner cannot reach the
application:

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
            port: ${server.port}
            # every port that has to be reachable from inside the container
            exposed-ports:
                - ${server.port}
                - ${management.server.port}
        alerts:
            ignored-rule-ids:
                - "40042"   # Spring Actuator Information Leak
            # finer than ignored-rule-ids: same fields as the ZAP Automation Framework 'alertFilter' job
            alert-filter:
                - rule-id: "10038"              # CSP header not set - the actuator serves no HTML
                  rule-name: Content Security Policy (CSP) Header Not Set
                  new-risk: False Positive
                  url: ".*/actuator/.*"
                  url-regex: true
                  methods: [GET]
        report:
            # relative to the working directory of the test JVM, i.e. the module directory
            output-dir: build/reports/security
            # optional: also list what the alert filters and ignored rules marked as false positive
            include-suppressed-alerts: true
            # optional, this is the default: the library's own report plus an XML for collecting the results
            templates:
                - template: bdd-modern-plus
                  file-name: security-report.html
                - template: traditional-xml
                  file-name: security-report.xml
```

See [Configuration — Base URL definition](Configuration#base-url-definition) and
[Multiple ports and services](Configuration#multiple-ports-and-services) for the `cucumbertest.server`
part.

> **`${management.server.port}` only works with a fixed management port.** With `RANDOM_PORT` the
> placeholder resolves to `0` here. See [Management port](#management-port) for the simpler setup.

### 4. Gradle task and runner

A dedicated task and suite keep the scan out of the regular Cucumber run:

```groovy
tasks.register('cucumberSecurity', Test) {
    group 'verification'
    dependsOn assemble
    exclude '**/*Tests*'
    include '**/*CucumberSecurity*'
    systemProperty 'spring.profiles.active', 'cucumberSecurity'

    // REQUIRED. ZAP serves its API only for requests whose Host header is 'zap' (see below),
    // and both JDK HTTP clients treat Host as restricted and would silently drop it.
    systemProperty 'sun.net.http.allowRestrictedHeaders', 'true'
    systemProperty 'jdk.httpclient.allowRestrictedHeaders', 'host'

    // optional: override the report directory of the profile, e.g. to collect it at the root project
    // systemProperty 'cucumbertest.security.report.output-dir', rootProject.projectDir.absolutePath

    onlyIf("Execute only if cucumberSecurity task is called directly") {
        gradle.startParameter.taskNames.contains("cucumberSecurity")
    }
}
```

> **The two `allowRestrictedHeaders` properties are not optional.** ZAP serves the proxy and its own
> REST API on the same port and tells them apart by the `Host` header: only the reserved name `zap`
> reaches the API. Addressing it as `localhost:<mappedPort>` — all Testcontainers can offer — is
> interpreted as "please proxy a request to localhost:&lt;mappedPort&gt;" instead. Without these
> properties the JDK strips the header and every ZAP API call fails in a way that is hard to read.

```kotlin
@Suite
@IncludeEngines("cucumber")
@SelectPackages("cucumber")
@ConfigurationParameter(key = Constants.EXECUTION_ORDER_PROPERTY_NAME, value = "lexical")
@ExcludeTags("ignore")
@IncludeTags("securityScan")
class CucumberSecurityRunner
```

Pin the execution order to `lexical` and put the scan scenario in a directory that sorts last (e.g.
`cucumber/zzz_securityscan/`). The scan must see the traffic of all other features.

### 5. Scan feature file

```gherkin
@securityScan
Feature: Security scan

    @securityExecuteScan
    Scenario: scan the application and fail on relevant findings
        Then I run the security scan for max. 30 minutes and fail on findings of risk "MEDIUM" or higher
```

Two tags matter:

| Tag | Meaning |
|-----|---------|
| `@securityScan` | Marks every feature that should contribute traffic; the runner includes this tag. |
| `@securityExecuteScan` | Marks the scan scenario itself. In [replay mode](#replay-mode) every scenario *without* this tag is skipped. |

## Configuration reference

All properties are optional. Prefix: `cucumbertest.security`.

| Property                  | Default                                | Description                                                                                                                              |
|---------------------------|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled`                 | `false`                                | Master switch. While `false`, every step and hook is a no-op.                                                                            |
| `scanner.image`           | `zaproxy/zap-stable:latest`            | Scanner image. A floating tag keeps the rule set current but makes runs irreproducible — pin a version when a build has to be repeatable. |
| `scanner.startup-timeout` | `5m`                                   | Container start-up timeout.                                                                                                              |
| `scanner.plugins`         | *(empty)*                              | Scanner add-ons to install on start-up. Needs marketplace access from the build agent.                                                   |
| `scanner.browser-enabled` | `false`                                | Let the scanner launch a headless browser for rules that need one (ZAP 40026, DOM based XSS). Off, because a REST API has no DOM. Since 3.12.0. |
| `scanner.database-recovery-log` | `false`                          | Let ZAP write the recovery log of its session database (`database.recoverylog`). Off, because the container is thrown away after the run; `true` restores ZAP's default. Since 3.15.0. |
| `scanner.max-request-body-size` | *(ZAP: 16 MB)*                   | Largest request body in bytes ZAP stores in its session database (`database.request.bodysize`). Longer bodies are cut off in storage, so passive rules and reports only see the stored part — see [Disk usage](#disk-usage). Since 3.16.0. |
| `scanner.max-response-body-size` | *(ZAP: 16 MB)*                  | Like `scanner.max-request-body-size`, for response bodies (`database.response.bodysize`). Since 3.16.0. |
| `scanner.container-log-max-size` | *(unset)*                       | Cap the log Docker keeps of ZAP's console output, e.g. `50m`. The test log still gets the full output. Since 3.16.0. |
| `target.host`             | `host.testcontainers.internal`         | How the application is reachable **from inside** the container.                                                                          |
| `target.port`             | *(the bound port)*                     | Primary port. When unset, the port the application actually bound is used.                                                               |
| `target.exposed-ports`    | *(empty)*                              | All host ports that must be reachable from the container (public, intranet, applications).                                               |
| `api.definition-urls`     | *(empty)*                              | OpenAPI definitions to import before the scan, to also attack endpoints no scenario touches.                                             |
| `scan.poll-interval`      | `10s`                                  | How often scan progress is polled.                                                                                                       |
| `scan.recurse`            | `true`                                 | Attack the whole tree below a target, not just the exact URL.                                                                            |
| `scan.in-scope-only`      | `false`                                | Also attack URLs the scanner does not consider part of a configured context.                                                             |
| `alerts.ignored-rule-ids` | *(empty)*                              | Scanner rule ids to ignore, e.g. ZAP `40042` = Spring Actuator Information Leak. Dropped by the gate and, since 3.11.0, left out of the report unless `report.include-suppressed-alerts` is set. |
| `alerts.alert-filter`     | *(empty)*                              | ZAP global alert filters that change the risk of matching alerts — see [Alert filters](#alert-filters). Since 3.13.0. |
| `alerts.min-confidence`   | `LOW`                                  | Findings below this confidence are dropped.                                                                                              |
| `report.title`            | `Security scan`                        | Report title.                                                                                                                            |
| `report.output-dir`       | `.`                                    | Directory the reports are written to, absolute or relative to the working directory. Set it in the profile; a system property of the same name overrides it. Without Spring, pass it to `ReportProperties`. |
| `report.templates`        | `bdd-modern-plus` → `security-report.html`, `traditional-xml` → `security-report.xml` | Every report to write, each a `template` and a `file-name` — see [Reports](#reports). Since 3.14.1, replaces `report.template` and `report.file-name`. |
| `report.include-suppressed-alerts` | `false`                         | Also list the alerts marked as false positive by `alerts.alert-filter` or `alerts.ignored-rule-ids`, in every report. The gate ignores them either way. Since 3.15.0. |
| `recording.export`        | `true`                                 | Export the recorded traffic (HAR) after the run.                                                                                         |
| `recording.export-path`   | `build/reports/security/recording.har` | Where the recording is written.                                                                                                          |
| `recording.replay-from`   | *(unset)*                              | Host path of a previously exported recording — see [Replay mode](#replay-mode).                                                          |

### Reports

> **Added in 3.14.1.**

`report.templates` lists every report written after the scan; each entry is a `template` and a
`file-name` below `report.output-dir`. Any
[ZAP report template](https://www.zaproxy.org/docs/desktop/addons/report-generation/templates/)
works, plus the library's own one:

| Template | Content |
|----------|---------|
| `bdd-modern-plus` | The library's own report. One self-contained HTML file built from ZAP's `traditional-json-plus`: counts per risk, an index of all alerts, and per alert the description, solution, references, CWE/WASC and every instance with its evidence, request and response. Embedded styles, no JavaScript — the instances fold away in `<details>`; long messages are cut at 20,000 characters. |
| `traditional-xml` | For collecting the results of several projects, e.g. into a management summary. |
| `traditional-html-plus`, `traditional-json-plus`, `sarif-json`, … | ZAP's own reports. |

```yaml
cucumbertest:
    security:
        report:
            output-dir: build/reports/security
            templates:
                - template: bdd-modern-plus
                  file-name: security-report.html
                - template: traditional-xml
                  file-name: security-report.xml
                - template: traditional-html-plus
                  file-name: security-report-zap.html
```

Without `templates` the two default reports are written: `bdd-modern-plus` as
`security-report.html` and `traditional-xml` as `security-report.xml`. A blank `template` or
`file-name` fails at start-up.

A template that fails does not cost the others: every report is attempted, then the scan fails with
the first error (the later ones are attached as suppressed exceptions).

**Suppressed alerts** (since 3.15.0) — marked as false positive by an `alerts.alert-filter` with
`new-risk: False Positive` or by `alerts.ignored-rule-ids` — are left out of every report by default.
`report.include-suppressed-alerts: true` lists them, so a review can see what was suppressed. An
alert filter with another `new-risk` suppresses nothing: those alerts are always reported at their
new risk. ZAP's own templates then show them with the confidence `False Positive`; `bdd-modern-plus`
puts them into a section *Suppressed alerts* after the findings and leaves them out of the counts
per risk. The gate is not affected: it drops false positives either way.

#### Jenkins

Publish the HTML and archive the rest:

```groovy
// Jenkinsfile
post {
    always {
        publishHTML(target: [
            reportName : 'Security scan',
            reportDir  : 'build/reports/security',
            reportFiles: 'security-report.html',
            keepAll    : true,
            alwaysLinkToLastBuild: true,
            allowMissing: true
        ])
        archiveArtifacts artifacts: 'build/reports/security/*', allowEmptyArchive: true
    }
}
```

Jenkins serves published HTML with `style-src 'self'` by default, which drops embedded styles. The
`bdd-modern-plus` report stays complete and readable without them — risks are words, the findings
are plain tables and lists. For the styled view, allow inline styles for published reports (Script
Console or `-D` on the controller):

```groovy
System.setProperty("hudson.model.DirectoryBrowserSupport.CSP",
    "sandbox allow-same-origin; default-src 'none'; img-src 'self'; style-src 'self' 'unsafe-inline';")
```

The report needs no JavaScript, so `script-src` stays closed.

### Alert filters

> **Added in 3.13.0.**

`alerts.ignored-rule-ids` drops a whole rule. `alerts.alert-filter` is finer: a filter can be limited
to a url, parameter, attack, evidence or HTTP methods (each optionally as regex) and can set any
risk. The fields are those of an `alertFilters` entry of the
[ZAP Automation Framework `alertFilter` job](https://www.zaproxy.org/docs/desktop/addons/alert-filters/automation/),
written in kebab-case, so a filter from a ZAP plan can be copied over:

```yaml
cucumbertest:
    security:
        alerts:
            alert-filter:
                - rule-id: "10038"   # CSP header not set - the actuator serves no HTML
                  new-risk: False Positive
                  url: ".*/actuator/.*"
                  url-regex: true
```

| Field             | Description                                                     |
|-------------------|-----------------------------------------------------------------|
| `rule-id`         | Mandatory, the scan rule id or the alert reference.             |
| `rule-name`       | Optional, the name of the rule. Only used in the log.           |
| `new-risk`        | `False Positive` *(default)*, `Info`, `Low`, `Medium` or `High`. |
| `url`             | Optional string to match against the alert url.                 |
| `url-regex`       | `true` if `url` is a regex.                                     |
| `parameter`       | Optional string to match against the alert parameter.           |
| `parameter-regex` | `true` if `parameter` is a regex.                               |
| `attack`          | Optional string to match against the alert attack.              |
| `attack-regex`    | `true` if `attack` is a regex.                                  |
| `evidence`        | Optional string to match against the alert evidence.            |
| `evidence-regex`  | `true` if `evidence` is a regex.                                |
| `methods`         | Optional list of HTTP methods.                                  |

`context` is not supported: the scan creates no ZAP context, so every filter is global. The filters
are registered right after ZAP started, before any traffic. The gate reads the alerts back from ZAP
and therefore sees the new risk; a `False Positive` alert is dropped as long as
`alerts.min-confidence` is above `INFORMATIONAL`, and appears in the reports only with
`report.include-suppressed-alerts: true`. A filter that ZAP rejects **fails the start of the
scan**, because a silently missing filter would change the verdict.

The **time budget** and the **risk that fails the build** are deliberately *not* properties. Both are
part of the Gherkin sentence, so a feature file states its own limits and no profile can silently
weaken the gate.

Risk and confidence levels, in order: `INFORMATIONAL` < `LOW` < `MEDIUM` < `HIGH`.

## Sentences

The composite sentence covers the default case — export the recording, import the optional API
definitions, scan, write every report of `report.templates` and fail on findings:

| Step | Purpose |
|------|---------|
| `I run the security scan for max. {int} minutes and fail on findings of risk {string} or higher` | Everything below in one sentence, then stops the scanner. |

The granular sentences exist for projects that need a different order or want to opt out of a single
part:

| Step | Purpose |
|------|---------|
| `I import the API definition {string} into the security scanner` | Import one OpenAPI definition. Failures are logged and ignored. |
| `I run the security scan for max. {int} minutes` | Scan every target and wait for the analysis to catch up. |
| `I ensure that no security finding has a risk of {string} or higher` | The gate on its own. |
| `I store the security scan reports to the directory {string}` | Write every report of `report.templates` into the directory. Since 3.14.1. |
| `I store the security scan report to the file {string}` | Write the first report of `report.templates`. |
| `I store the security scan report with template {string} to the file {string}` | Write one report with any template, e.g. `traditional-html-plus` or `bdd-modern-plus`. Since 3.14.1. |
| `I export the recorded security scan traffic to the file {string}` | Write the HAR recording. |
| `I make sure that the security scanner is stopped` | Stop the container. |

Example with the granular sentences:

```gherkin
@securityScan
Feature: Security scan

    @securityExecuteScan
    Scenario: scan the application and keep the artifacts
        Then I export the recorded security scan traffic to the file "build/reports/security/recording.har"
        And I import the API definition "http://host.testcontainers.internal:8080/v3/api-docs" into the security scanner
        And I run the security scan for max. 30 minutes
        And I store the security scan reports to the directory "build/reports/security"
        And I store the security scan report with template "sarif-json" to the file "build/reports/security/security-report.sarif.json"
        And I ensure that no security finding has a risk of "MEDIUM" or higher
        And I make sure that the security scanner is stopped
```

The failure message lists every blocking finding with risk, confidence, rule id, method, URL and —
when the scanner reports one — the parameter that triggered it.

An application usually listens on more than one port (public, intranet, applications) and scanners
keep a separate tree per `host:port`, so both the scan and the alert query run **per base URL**.
Filtering on a single one would silently drop findings on the others.

## Replay mode

A full run is slow: the functional suite has to produce the traffic before anything can be scanned.
To iterate on the scan itself, replay a recording from an earlier run:

```yaml
cucumbertest:
    security:
        recording:
            replay-from: build/reports/security/recording.har
```

Every scenario without `@securityExecuteScan` is then skipped (`TestAbortedException`), the
recording is imported into the scanner, and only the scan runs.

The recording is exported **before** the scan on purpose. At that point it holds exactly the traffic
the functional scenarios produced, which is what replaying it should reproduce. Exporting afterwards
would fold the scanner's own attack requests into the recording; replaying that both re-raises every
finding the attacks provoked and makes the next scan roughly ten times larger.

## Replacing the scanner

Publish your own `SecurityScanner` bean:

```kotlin
@Bean
fun securityScanner(/* … */): SecurityScanner {
    return MyOtherScanner(/* … */)
}
```

The single `SecurityScanner` bean of the auto-configuration is declared
`@ConditionalOnMissingBean(SecurityScanner::class)`, so yours wins and ZAP is never started. No
feature file, tag, property, sentence, Gradle task or CI change is needed.

Since 3.14.1 the scanner writes one report per call: `storeReport(template: String, destination: Path)`.
The template name means something only to the scanner, just like the image name; the library's own
`bdd-modern-plus` (`ReportProperties.OWN_HTML_TEMPLATE`) is rendered by `ZapSecurityScanner`, so
another scanner decides itself what to do with it.

Since 3.10.0 that is **one** bean: `ZapSecurityScanner.create(properties)` builds the container and
the API client internally, so there are no `ZapContainer` and `ZapApiClient` beans left to override.

## Architecture

```
  Feature files ──@securityScan──┐
                                 │   this module
  SecurityScanHooks  ────────────┤   (….security.hooks / .glue)
  ThenSecurityScanGlue ──────────┘
            │
            ▼
  SecurityScanSession ───────────┐
  SecurityScan       ────────────┤   scanner independent
  SecurityAlertGate  ────────────┘   (com.ragin.bdd.cucumber.security, security-core)
            │
            │ SecurityScanner (interface = the seam)
            ▼
  ZapSecurityScanner ────────────┐
  ZapContainer                   │   product specific
  ZapApiClient                   │   (….security.zap, security-core)
                          ───────┘

  SecurityAlert, SecurityRisk, ProxyEndpoint      (….security.models, security-core)
  SecurityScanProperties + one type per group     (….security.config, security-core)
  SecurityScanExtension                           (….security.junit, security-core)
```

| Class                                                | Module        | Responsibility                                                                               |
|------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------|
| `SecurityScanHooks`                                  | security      | Starts the scanner, exposes the host ports, wires the proxy, skips scenarios in replay mode. |
| `ThenSecurityScanGlue`                               | security      | The Gherkin sentences. Free of any product name.                                             |
| `SecurityScanBeanConfig`                             | security      | The auto-configuration: properties, scanner and session bean.                                |
| `SecurityScanSession`                                | security-core | The lifecycle — start, hand out the proxy, scan, gate, stop. Shared with the jUnit entry point. |
| `SecurityScan`                                       | security-core | Orchestration — what to attack and in which order.                                           |
| `SecurityAlertGate`                                  | security-core | The verdict — ignore list, confidence threshold, risk threshold, failure message.            |
| `SecurityScanner`                                    | security-core | The seam every implementation has to satisfy.                                                |
| `SecurityScanExtension`                              | security-core | jUnit 5 lifecycle for a suite that is not Cucumber — see [Security Scan without Cucumber](Security-Scan-Core). |
| `ZapSecurityScanner`, `ZapContainer`, `ZapApiClient` | security-core | The only classes that know ZAP exists.                                                       |

## Upgrading from 3.9.0

Feature files, tags, properties, profiles, the glue constant and the Gradle task are **unchanged**.
The items below only concern a project that reached past the Gherkin sentences into the beans of
the security module.

| 3.9.0 | 3.10.0 |
|-------|--------|
| `SecurityScanProperties` carried `@ConfigurationProperties` | Plain data class, so the core module stays free of Spring. `SecurityScanBeanConfig` binds the prefix — named by `SecurityScanProperties.PREFIX` — with a `Binder`, which gives the same relaxed, constructor based binding. **Configuration files are unchanged.** |
| `SecurityScan` bean | `SecurityScanSession` bean, which owns the scan and the scanner lifecycle. The hook and the steps share it, so the target list and the attack always work on the same state. `session.scan` still exposes the granular operations. |
| `ZapContainer` and `ZapApiClient` beans | Gone. `ZapSecurityScanner.create(properties)` builds the stack; the single `SecurityScanner` bean stays `@ConditionalOnMissingBean`, so [replacing the scanner](#replacing-the-scanner) still costs one bean. |
| ZAP API client on Spring's `RestClient` | JDK HTTP client. The `jdk.httpclient.allowRestrictedHeaders=host` system property the setup already required is unchanged. |

## Changes in 3.11.0

No configuration change is required; all three items apply on upgrade.

**The report directory comes from the configuration.** `cucumbertest.security.report.output-dir` is
set in the profile like every other property, and a system property of the same name still
overrides it — so an existing Gradle task that sets the system property keeps working, but the
system property is no longer needed. The framework independent core module reads no system
properties: a project that creates `SecurityScanProperties` itself passes the directory to
`ReportProperties(outputDir = …)` — see
[Security Scan without Cucumber](Security-Scan-Core#scan-session).

**`alerts.ignored-rule-ids` is applied to the report.** Up to 3.10.0 the ignore list was only used by
the gate, so the HTML report still listed every ignored rule. ZAP now marks each ignored rule id as
false positive through a global alert filter registered right after start — before any proxied or
replayed traffic — and the report is generated with
`includedConfidences=Low|Medium|High|Confirmed`, so false positives are left out. The filters need
the `alertFilters` add-on, which `zap-stable` bundles; without it a warning is logged and only the
report is affected, the gate still drops the rules.

**Fixed: the scan failed with `Unrecognized token 'ZAP'`.** The JDK HTTP client talks HTTP/2 by
default and ZAP accepts the `h2c` upgrade on the first API call. HTTP/2 has no `Host` header, so
every later call lost the `Host: zap` that separates ZAP's API from its proxy: ZAP forwarded the call
to `localhost:<port>` and answered with a 502 error page instead of JSON — typically on the start of
the active scan. The ZAP API client is pinned to HTTP/1.1 now. The two `allowRestrictedHeaders`
system properties are still required.

## Changes in 3.12.0

**The browser based scan rules are disabled by default.** ZAP rule `40026`, Cross Site Scripting
(DOM Based), launches a browser. A REST API has no DOM to attack, and the scanner container logged
`RedirectScript - Failed to configure ZAP extension on browser launch` while the rule tried to start
one. `cucumbertest.security.scanner.browser-enabled: true` restores the previous behavior.

## Changes in 3.14.1

**Breaking: several reports, `report.templates` replaces `report.template` and `report.file-name`.**
The scan writes a list of reports now, each with its own template and file name. Move the old two
properties into one entry of `report.templates`:

```yaml
# before
cucumbertest:
    security:
        report:
            template: traditional-html-plus
            file-name: security-report.html
# after
cucumbertest:
    security:
        report:
            templates:
                - template: traditional-html-plus
                  file-name: security-report.html
```

A blank `template` or `file-name` fails at start-up. Without Spring:
`ReportProperties(outputDir = …, templates = listOf(ReportTemplateProperties(template = …, fileName = …)))`
— see [Security Scan without Cucumber](Security-Scan-Core#reports).

**The default changes** from one `traditional-html` report to two: the library's own `bdd-modern-plus`
HTML (`security-report.html`) and `traditional-xml` (`security-report.xml`). A CI job that publishes
`security-report.html` keeps working and now shows the new report.

**Own `SecurityScanner` implementations** have to take the template:
`storeReport(template: String, destination: Path)` — see [Replacing the scanner](#replacing-the-scanner).

**New:** the all-in-one HTML report `bdd-modern-plus` and the sentences
`I store the security scan reports to the directory {string}` and
`I store the security scan report with template {string} to the file {string}` — see
[Reports](#reports) and [Sentences](#sentences). `I store the security scan report to the file {string}`
writes the first entry of `report.templates`.

The tag 3.14.0 holds the same changes; 3.14.1 only changes how the modules are published.

## Changes in 3.15.0

**ZAP's database recovery log is off by default.** ZAP keeps its session in a database and writes a
recovery log for it. The scanner container is thrown away after the run, so the log only costs disk
I/O and scan time. The scan now starts ZAP with `-config database.recoverylog=false`;
`cucumbertest.security.scanner.database-recovery-log: true` restores ZAP's own behavior. Without
Spring: `ScannerProperties(databaseRecoveryLog = true)`.

**New: suppressed alerts in the reports.** `cucumbertest.security.report.include-suppressed-alerts: true`
lists the alerts that `alerts.alert-filter` or `alerts.ignored-rule-ids` marked as false positive —
see [Reports](#reports). The default `false` keeps the reports as they were, and the gate is not
affected. Without Spring: `ReportProperties(includeSuppressedAlerts = true)`.

## Disk usage

> **Added in 3.16.0.**

The image aside, ZAP's disk usage comes from what it records while the suite runs. In some
environments this took several GB. All of it lives in the container, which takes up space on the
Docker host, and disappears when the container is removed:

- **Session database** (`/home/zap/.ZAP/session`). Usually the biggest part. ZAP stores every
  request and response the functional scenarios send through the proxy, plus every attack message
  that raised an alert, each with a body of up to 16 MB. The database never shrinks while ZAP runs.
  Uploads, file downloads and large JSON lists grow it fastest.
- **Alert instances.** ZAP stores one message per alert instance and does not limit the alerts per
  rule, so many endpoints with the same finding multiply the database.
- **Console output.** Docker keeps a copy of everything ZAP prints, with no limit by default.
- **Recording and reports.** `recording.har` and the JSON report the HTML report is rendered from
  hold full bodies as well, so they grow with the database.

To see which part dominates, run these just before the scan finishes:

```shell
docker exec <zap-container> du -ah /home/zap/.ZAP | sort -h | tail -20
ls -lh "$(docker inspect --format '{{.LogPath}}' <zap-container>)"
```

Everything below is off by default:

```yaml
cucumbertest:
    security:
        scanner:
            # store at most 64 KB of each body; passive rules and reports only see that part
            max-request-body-size: 65536
            max-response-body-size: 65536
            # cap Docker's copy of the console output
            container-log-max-size: 50m
```

Without Spring: `ScannerProperties(maxRequestBodySize = …, maxResponseBodySize = …, containerLogMaxSize = …)`.

ZAP's `database.recoverylog` is already off since 3.15.0 (see `scanner.database-recovery-log`).
During an active scan, ZAP does not store the attack messages that raised nothing, because
`scanner.persistTemporaryMessages` is off in daemon mode.

## Management port

When the actuator runs on its own port, the scan only exposes the application port to the scanner
container, unless every port is listed in `cucumbertest.security.target.exposed-ports`. With
`RANDOM_PORT`, placeholders like `${management.server.port}` resolve to `0` there, so they do not help.

The simplest solution for the tests is to run the actuator on the application port:

```yaml
management:
  server:
    port: ${server.port}
```

Spring Boot then starts no separate management server, `/actuator/...` is answered by the
application port and the scan covers it without any further configuration.

## Notes and caveats

- Automated scanners produce false positives. Every finding has to be checked manually; use
  `cucumbertest.security.alerts.ignored-rule-ids` or a narrower
  [`alerts.alert-filter`](#alert-filters) for the ones you have assessed and accepted, with a comment
  saying why. Ignored rules are dropped by the gate and left out of the report, unless
  `report.include-suppressed-alerts` lists them for a review.
- A floating image tag means two builds of the same commit can report different findings.
- The scan only covers what the proxy recorded. Growing the functional suite grows the attack
  surface.
- The security hooks run at Cucumber order 10 and 11, after the state reset at order 3 — the proxy
  is configured on the `ScenarioContext`, which an earlier reset would undo.
