# bbd-cucumber-gherkin-lib

A Cucumber/Gherkin library for Spring that ships ready-to-use BDD step definitions for REST API and database testing.
Add the dependency, configure a Spring test context, and write `.feature` files — no step implementation boilerplate required.

**New here?** Start with [Getting Started](Getting-Started). **Looking for a sentence?** See
[All Steps — Quick Reference](Steps-Reference). **Upgrading?** See [Upgrading](Upgrading).

The sidebar on the right lists every page.

---

## What's new in 4.1.0

| Feature | Page |
|---------|------|
| `${KEY}` context placeholders in request and expected bodies | [Concepts](Concepts#key-in-bodies) |
| Several named REST clients (e.g. mutual TLS with a Spring SSL bundle) | [Configuration — HTTP Client](Configuration-HTTP-Client#multiple-rest-clients) |
| New sentence `that the REST client {string} is used` | [Given — Request Setup](Steps-Given#select-the-rest-client) |
| A service can name its REST client | [Configuration — Services](Configuration-Services#select-the-rest-client-of-a-service) |
| Switch off the host name check separately | [Configuration — HTTP Client](Configuration-HTTP-Client#disable-ssl-verification) |
| Configure the HTTP client in code (`customize`) | [Extending](Extending#configure-the-http-client) |
| Poll from own glue, `RestExecutor` without subclassing | [Extending](Extending) |
| Breaking and behaviour changes | [Upgrading from 4.0.x to 4.1.0](Upgrading#upgrading-from-40x-to-410) |

## Setup

| Page | What it covers |
|------|----------------|
| [Getting Started](Getting-Started) | Full working example from dependency to first passing test |
| [Installation](Installation) | Maven, Gradle (Groovy and Kotlin DSL), BOM, modules |
| [Configuration](Configuration) | Runner, bearer tokens, predefined context values, base URL, database |
| [Configuration — Services and Ports](Configuration-Services) | Several web servers, routing by path, `/actuator` |
| [Configuration — HTTP Client](Configuration-HTTP-Client) | Proxy, SSL checks, several REST clients, mutual TLS |
| [Concepts](Concepts) | Given/When/Then conventions, ScenarioContext, placeholders, file paths |
| [Reporting](Reporting) | Console output, report attachments, credential obfuscation, log levels |
| [Upgrading](Upgrading) | Breaking changes and migration steps per version |
| [Extending](Extending) | Own glue, `RestExecutor`, own HTTP client |

## Step Reference

| Page | What it covers |
|------|----------------|
| [All Steps — Quick Reference](Steps-Reference) | Every step signature in one table |
| [Given — Authentication](Steps-Given-Authentication) | Define users, set Bearer tokens |
| [Given — Request Setup](Steps-Given) | Base paths, target service, REST client, request body, headers |
| [Given — Context](Steps-Given-Context) | Store static values, reset context |
| [When — REST Calls](Steps-When) | GET/POST/PUT/PATCH/DELETE, form-data and url-encoded requests |
| [When — Polling](Steps-When-Polling) | Poll an endpoint until a condition is met |
| [Then — Validation](Steps-Then-Validation) | Assert status code, response body, headers |
| [Then — Context](Steps-Then-Context) | Store response fields for later steps |
| [Then — Timing](Steps-Then-Time) | Wait for async processing, assert execution time |
| [Common — Dates](Steps-Common-Dates) | Generate dynamic past/future dates |
| [Common — Database](Steps-Common-Database) | Liquibase scripts, SQL execution, CSV result comparison |
| [JSON-Unit](JSON-Unit) | Matchers, custom matchers, flexible comparison (ignore fields/order/extra elements) |

## Security

| Page | What it covers |
|------|----------------|
| [Security Scan (DAST)](Security-Scan) | Route the Cucumber run through a security scanner proxy and fail the build on findings |
| [Security Scan without Cucumber](Security-Scan-Core) | The same scan from a plain jUnit suite — no Cucumber and no Spring |
| [Security Scan — Version notes](Security-Scan-Changes) | What changed in the scan module from version to version |
| [CVE Scan of the Dependencies](CVE-Scan) | Scan the libraries on the test classpath, or the packaged application, for known vulnerabilities |
| [CVE Scan without Cucumber](CVE-Scan-Core) | The same CVE scan from a plain jUnit suite, database sources for firewalled build agents |
