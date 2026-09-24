# bbd-cucumber-gherkin-lib

A Cucumber/Gherkin library for Spring that ships ready-to-use BDD step definitions for REST API and database testing.
Add the dependency, configure a Spring test context, and write `.feature` files — no step implementation boilerplate required.

**New here?** Start with [Getting Started](Getting-Started).

---

## Setup

| Page | What it covers |
|------|----------------|
| [Getting Started](Getting-Started) | Full working example from dependency to first passing test |
| [Installation](Installation) | Maven, Gradle (Groovy and Kotlin DSL), BOM |
| [Configuration](Configuration) | Spring setup, bearer tokens, multiple ports and services, proxy, SSL, database support |
| [Reporting](Reporting) | Console output, report attachments, credential obfuscation, log levels |
| [Concepts](Concepts) | Given/When/Then conventions, ScenarioContext, file paths, And/But keywords |
| [Security Scan (DAST)](Security-Scan) | Route the Cucumber run through a security scanner proxy and fail the build on findings |
| [Security Scan without Cucumber](Security-Scan-Core) | The same scan from a plain jUnit suite — scan session and jUnit 5 extension, no Cucumber and no Spring |
| [CVE Scan of the Dependencies](CVE-Scan) | Scan the libraries on the test classpath — or the packaged application — for known vulnerabilities and fail the build from a severity |
| [CVE Scan without Cucumber](CVE-Scan-Core) | The same CVE scan from a plain jUnit suite, database sources for firewalled build agents |

## Step Reference

| Page | What it covers |
|------|----------------|
| [All Steps — Quick Reference](Steps-Reference) | Every step signature in one table |
| [Given — Authentication](Steps-Given-Authentication) | Define users, set Bearer tokens |
| [Given — Request Setup](Steps-Given) | Base paths, file paths, headers, URL, request body |
| [Given — Context](Steps-Given-Context) | Store static values, reset context |
| [When — REST Calls](Steps-When) | Execute GET/POST/PUT/PATCH/DELETE requests |
| [When — Polling](Steps-When-Polling) | Poll an endpoint until a condition is met |
| [Then — Validation](Steps-Then-Validation) | Assert status code, response body, headers |
| [Then — Context](Steps-Then-Context) | Store response fields for later steps |
| [Then — Timing](Steps-Then-Time) | Wait for async processing, assert execution time |
| [Common — Dates](Steps-Common-Dates) | Generate dynamic past/future dates |
| [Common — Database](Steps-Common-Database) | Liquibase scripts, SQL execution, CSV result comparison |
| [Then — Security Scan](Security-Scan#sentences) | Run the DAST scan, write the report, fail on findings |
| [Then — CVE Scan](CVE-Scan#sentences) | Scan the dependencies or artifacts for known vulnerabilities, fail from a severity |

## JSON Validation

| Page | What it covers |
|------|----------------|
| [JSON-Unit](JSON-Unit) | Built-in matchers, custom matchers, flexible comparison (ignore fields/order/extra elements) |
