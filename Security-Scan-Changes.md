# Security Scan — Version notes

What changed in the [Security Scan (DAST)](Security-Scan) module from version to version.
Read this when you upgrade a project that already uses the scan.

* [Changes in 3.16.0](#changes-in-3160) — disk usage caps
* [Changes in 3.15.0](#changes-in-3150) — suppressed alerts in the reports, no recovery log
* [Changes in 3.14.1](#changes-in-3141) — **breaking:** `report.templates`
* [Changes in 3.13.0](#changes-in-3130) — alert filters
* [Changes in 3.12.0](#changes-in-3120) — browser based scan rules off by default
* [Changes in 3.11.0](#changes-in-3110) — report directory from the profile, ignored rules left out of the report
* [Upgrading from 3.9.0](#upgrading-from-390) — the module split into `security` and `security-core`

## Changes in 3.16.0

**New:** three opt-in `scanner` properties cap what ZAP writes to disk — see
[Disk usage](Security-Scan#disk-usage).

## Changes in 3.15.0

**ZAP's database recovery log is off by default.** ZAP keeps its session in a database and writes a
recovery log for it. The scanner container is thrown away after the run, so the log only costs disk
I/O and scan time. The scan now starts ZAP with `-config database.recoverylog=false`;
`cucumbertest.security.scanner.database-recovery-log: true` restores ZAP's own behavior. Without
Spring: `ScannerProperties(databaseRecoveryLog = true)`.

**New: suppressed alerts in the reports.** `cucumbertest.security.report.include-suppressed-alerts: true`
lists the alerts that `alerts.alert-filter` or `alerts.ignored-rule-ids` marked as false positive —
see [Reports](Security-Scan#reports). The default `false` keeps the reports as they were, and the gate is not
affected. Without Spring: `ReportProperties(includeSuppressedAlerts = true)`.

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
`storeReport(template: String, destination: Path)` — see [Replacing the scanner](Security-Scan#replacing-the-scanner).

**New:** the all-in-one HTML report `bdd-modern-plus` and the sentences
`I store the security scan reports to the directory {string}` and
`I store the security scan report with template {string} to the file {string}` — see
[Reports](Security-Scan#reports) and [Sentences](Security-Scan#sentences). `I store the security scan report to the file {string}`
writes the first entry of `report.templates`.

The tag 3.14.0 holds the same changes; 3.14.1 only changes how the modules are published.

## Changes in 3.13.0

**New:** `alerts.alert-filter` changes the risk of single alerts — see
[Alert filters](Security-Scan#alert-filters).

## Changes in 3.12.0

**The browser based scan rules are disabled by default.** ZAP rule `40026`, Cross Site Scripting
(DOM Based), launches a browser. A REST API has no DOM to attack, and the scanner container logged
`RedirectScript - Failed to configure ZAP extension on browser launch` while the rule tried to start
one. `cucumbertest.security.scanner.browser-enabled: true` restores the previous behavior.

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

## Upgrading from 3.9.0

Feature files, tags, properties, profiles, the glue constant and the Gradle task are **unchanged**.
The items below only concern a project that reached past the Gherkin sentences into the beans of
the security module.

| 3.9.0 | 3.10.0 |
|-------|--------|
| `SecurityScanProperties` carried `@ConfigurationProperties` | Plain data class, so the core module stays free of Spring. `SecurityScanBeanConfig` binds the prefix — named by `SecurityScanProperties.PREFIX` — with a `Binder`, which gives the same relaxed, constructor based binding. **Configuration files are unchanged.** |
| `SecurityScan` bean | `SecurityScanSession` bean, which owns the scan and the scanner lifecycle. The hook and the steps share it, so the target list and the attack always work on the same state. `session.scan` still exposes the granular operations. |
| `ZapContainer` and `ZapApiClient` beans | Gone. `ZapSecurityScanner.create(properties)` builds the stack; the single `SecurityScanner` bean stays `@ConditionalOnMissingBean`, so [replacing the scanner](Security-Scan#replacing-the-scanner) still costs one bean. |
| ZAP API client on Spring's `RestClient` | JDK HTTP client. The `jdk.httpclient.allowRestrictedHeaders=host` system property the setup already required is unchanged. |
