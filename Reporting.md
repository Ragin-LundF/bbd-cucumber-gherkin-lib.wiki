# Reporting

* [Reading the output](#reading-the-output)
* [What is reported](#what-is-reported)
* [Obfuscated credentials](#obfuscated-credentials)
* [Making the output visible](#making-the-output-visible)
* [Reporting from your own code](#reporting-from-your-own-code)

The library reports in two places at once. Short summary lines go to the log, so they appear on the
console and next to the step in the Cucumber report. Payloads — bodies, headers, query results —
are attached to the report as named blocks that the HTML report shows collapsed, and are never
logged, so a large response cannot flood the console.


---

## Reading the output

One line per request and one per response, with no setup at all:

```
INFO ScenarioReporter - → DELETE /api/v1/unauthorized
INFO ScenarioReporter - ← 401 UNAUTHORIZED  (12 ms)
```

The full vocabulary:

| Line | Meaning |
|------|---------|
| `→ GET <url>` | a request is being sent |
| `← 200 OK  (23 ms)` | the response, with the time the call took |
| `← no response  (23 ms)` | the call produced no response |
| `↻ poll 1/10 - 200 OK` | one polling attempt |
| `↻ polling finished after 3 of 10 attempts` | polling ended |
| `⛁ Liquibase script <path>` | a Liquibase changelog was executed |
| `⛁ SQL file <path>` | an SQL file was executed |
| `⛁ query from <path>` | a query was executed for a result comparison |
| `⛁ 12 rows returned` | the size of a query result |
| `<key> = <value>  (from <jsonPath>)` | a response field was stored in the context |
| `execution time 42 ms (limit 100 ms)` | the execution-time assertion |
| `waiting for 500 ms` | the wait step |

Alongside them, the report carries collapsed blocks named `Request body`, `Response body`,
`Request headers`, `Response headers`, `Form data`, `SQL`, `Query result (CSV)` and
`Expected (CSV)`. A failed body comparison attaches `Expected body` and `Actual body` instead of
writing both into the log, and a failed scenario attaches
`Response body of the failed scenario`.

A body whose content type is `pdf`, `octet-stream` or `zip` is described rather than attached —
attaching binary content as text produces noise, not information.

> **Changed in 3.8.0:** The previous format is gone. The log line `Executing call to [GET][...]` and
> the expanded `Request:` / `Response:` / `Status Code:` blocks were replaced by the lines above.
> A CI job that greps the old strings needs updating. The response duration is new.


---

## What is reported

The summary lines are always reported. These switches only decide how much detail is attached next
to them.

| Key | Default | Effect |
|-----|---------|--------|
| `request-body` | `true` | Attach the request body. |
| `response-body` | `true` | Attach the response body. |
| `headers` | `false` | Attach request and response headers, with sensitive values obfuscated. |
| `sql` | `false` | Attach the SQL that the database steps executed. |
| `pretty-json` | `true` | Indent a JSON payload before attaching it. |
| `max-body-length` | `8192` | Truncate a longer payload and append `... truncated, N more characters`. Set to `0` or less to disable truncation. |

application.properties:
```properties
cucumberTest.logging.request-body=true
cucumberTest.logging.response-body=true
cucumberTest.logging.headers=false
cucumberTest.logging.sql=false
cucumberTest.logging.pretty-json=true
cucumberTest.logging.max-body-length=8192
```

or

application.yaml:
```yaml
cucumberTest:
  logging:
    request-body: true
    response-body: true
    headers: false
    sql: false
    pretty-json: true
    max-body-length: 8192
```

Every key is optional. A payload that cannot be parsed as JSON is attached unchanged.


---

## Obfuscated credentials

A usable token in a shared HTML report or a CI log is a leak, so credentials are masked before
anything is attached or logged. The first and the last third of a value stay readable and the
middle third is replaced with `*`, which keeps a token recognisable without making it usable.

These headers are obfuscated by name, compared case-insensitively:

```
authorization, proxy-authorization, cookie, set-cookie, x-api-key
```

In addition, a `Bearer`, `Basic` or `Digest` credential is masked wherever it appears inside an
attached payload — an API that echoes the request, or an error response that quotes it, carries the
credential with it. The replacement keeps the original length, so a JSON payload stays valid JSON.

The header list is deliberately **not** configurable.


---

## Making the output visible

Everything the library reports goes through `com.ragin.bdd.cucumber`, so one log level controls all
of it. Set it to `WARN` to silence the library, or to `DEBUG` to also see scenario starts, database
resets and per-field matcher traces.

application.properties:
```properties
logging.level.com.ragin.bdd.cucumber=INFO
```

or

application.yaml:
```yaml
logging:
  level:
    com.ragin.bdd.cucumber: INFO
```

With Gradle, nothing reaches the console unless the test task is told to pass it through. Without
this, a failure is reduced to an exception type and a line number:

```groovy
test {
    testLogging {
        showStandardStreams = true
        exceptionFormat = 'full'
    }
}
```

For the scenario and step tree, add the library's report plugin to the runner — see
[Support JUnit 5](Configuration#support-junit-5).


---

## Reporting from your own code

Every glue class that extends the library's base classes has a `reporter` available, so a custom
step can report the same way the built-in ones do:

```kotlin
class MyGlue(
    jsonUtils: BddJsonUtils,
    bddProperties: BddProperties
) : BaseCucumberCore(
    jsonUtils = jsonUtils,
    bddProperties = bddProperties
) {
    @Then("that the invoice total is plausible")
    fun thenInvoiceTotalIsPlausible() {
        reporter.summary(line = "invoice check passed")
        reporter.attachJson(name = "Invoice", json = ScenarioStateContext.latestResponse?.body)
    }
}
```

| Method | Where it goes |
|--------|---------------|
| `summary(line)` | one short line, visible in the report and on the console |
| `attachJson(name, json)` | a collapsed block, indented when `pretty-json` is enabled |
| `attachText(name, text)` | a collapsed block |
| `attachBody(name, body, contentSubtype)` | a collapsed block, rendered according to the content type |
| `attachHeaders(name, headers)` | a collapsed block, obfuscated; does nothing unless `headers` is enabled |
| `attachComparison(expected, actual)` | two collapsed blocks for a failed comparison |

Every method is a no-op when no scenario is running, so reporting can never fail a test.

To build a URL for a service the same way the `When` steps do, use
`BaseRESTExecutionGlue.targetUrlFor(path)` — see [Multiple ports and services](Configuration-Services#multiple-ports-and-services).
