# When — Polling

* [Introduction](#introduction)
* [Configure Polling](#configure-polling)
* [Poll Until HTTP Code Matches](#poll-until-http-code-matches)
* [Poll Until HTTP Code and Body Match (JSON file)](#poll-until-http-code-and-body-match-json-file)
* [Poll Until HTTP Code and Body Match (inline JSON)](#poll-until-http-code-and-body-match-inline-json)
* [Poll from your own glue](#poll-from-your-own-glue)


---

## Introduction

Polling steps call an endpoint repeatedly until the expected HTTP status code (and optionally response body) is received, or until the configured retry limit is exhausted.

Use polling instead of `Then I wait for {long} ms` ([Then — Timing](Steps-Then-Time#wait-for-processing)) when the endpoint gives an observable signal that processing is complete — poll until the signal appears rather than sleeping for a fixed time.

The polling configuration resets before each scenario. The URL and body must be set with `Given` steps before the polling `When` step runs.


---

## Configure Polling

**Single-line (preferred):**
```gherkin
Given that a request polls every {int} seconds for {int} times
```

**Two separate steps** (useful when splitting config between `Background` and `Scenario`):
```gherkin
Given that a requests polls every {int} seconds
And that a requests polls for {int} times
```

Example using both:
```gherkin
Feature: Async jobs

  Background:
    Given that all URLs are relative to "/api/v1/jobs"
    And that a requests polls every 2 seconds

  Scenario: Short job completes in under 10 seconds
    And that a requests polls for 5 times
    And that the API path is "/job-123"
    When executing an authorized GET poll request until the response code is 200

  Scenario: Long job allows more retries
    And that a requests polls for 15 times
    And that the API path is "/job-456"
    When executing an authorized GET poll request until the response code is 200
```


---

## Poll Until HTTP Code Matches

Polls until the response status code equals the expected value. The response body is ignored.

**Authorized:**
```gherkin
When executing an authorized {httpMethod} poll request until the response code is {int}
```

**Unauthorized:**
```gherkin
When executing a {httpMethod} poll request until the response code is {int}
```

```gherkin
Scenario: Wait for a resource to become available
  Given that a request polls every 1 seconds for 10 times
  And that the API path is "/api/v1/resources/abc"
  When executing an authorized GET poll request until the response code is 200

Scenario: Wait for a background deletion to complete
  Given that a request polls every 2 seconds for 5 times
  And that the API path is "/api/v1/jobs/cleanup-123"
  When executing a GET poll request until the response code is 204
```


---

## Poll Until HTTP Code and Body Match (JSON file)

> Expected bodies may contain `${KEY}` context placeholders, see
> [Context placeholders in strings](Concepts#context-placeholders-in-strings).

Polls until both the response code and the response body match. The expected body is loaded from a file.

**Authorized:**
```gherkin
When executing an authorized {httpMethod} poll request until the response code is {int} and the body is equal to file {string}
```

**Unauthorized:**
```gherkin
When executing a {httpMethod} poll request until the response code is {int} and the body is equal to file {string}
```

```gherkin
Feature: Job processing

  Background:
    Given that all file paths are relative to "features/jobs"
    And that a request polls every 1 seconds for 10 times

  Scenario: Job completes with expected status
    Given that the API path is "/api/v1/jobs/job-123"
    When executing an authorized GET poll request until the response code is 200 and the body is equal to file "expected/job_complete.json"

  Scenario: Public job reaches completed state
    Given that the API path is "/api/v1/public/jobs/job-456"
    When executing a GET poll request until the response code is 200 and the body is equal to file "expected/job_complete.json"
```

`features/jobs/expected/job_complete.json`:
```json
{
  "status": "COMPLETED",
  "result": "${json-unit.matches:isValidUUID}"
}
```

See [JSON-Unit](JSON-Unit) for available matchers in the expected file.


---

## Poll Until HTTP Code and Body Match (inline JSON)

> Expected bodies may contain `${KEY}` context placeholders, see
> [Context placeholders in strings](Concepts#context-placeholders-in-strings).

Polls until both the response code and the response body match an inline JSON doc-string.

**Authorized:**
```gherkin
When executing an authorized {httpMethod} poll request until the response code is {int} and the body is equal to
  """
  { "status": "DONE" }
  """
```

**Unauthorized:**
```gherkin
When executing a {httpMethod} poll request until the response code is {int} and the body is equal to
  """
  { "status": "DONE" }
  """
```

```gherkin
Scenario: Wait for job to report SUCCESSFUL
  Given that a request polls every 1 seconds for 5 times
  And that the API path is "/api/v1/jobs/job-123"
  When executing an authorized GET poll request until the response code is 200 and the body is equal to
    """
    {
      "status":  "SUCCESSFUL",
      "jobId":   "job-123"
    }
    """

Scenario: Public endpoint — wait for READY state
  Given that a request polls every 2 seconds for 3 times
  And that the API path is "/api/v1/public/status"
  When executing a GET poll request until the response code is 200 and the body is equal to
    """
    { "ready": true }
    """
```

Examples: [bdd-cucumber-gherkin-lib/src/test/resources/features/polling/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/bdd-cucumber-gherkin-lib/src/test/resources/features/polling/)


---

## Poll from your own glue

> **Added in 4.1.0.**

Own glue on top of `BaseRESTExecutionGlue` (see [Extending](Extending#own-glue-on-top-of-the-rest-glue))
can poll through the protected function:

```kotlin
protected final fun executePollRequestUntilResponseIsEqual(
    httpMethod: HttpMethod,
    authorized: Boolean,
    expectedStatusCode: Int,
    expectedBody: String? = null
)
```

It sends the prepared request (path from `uriPath`, body from `editableBody`) until the status code and,
if given, the body match. It uses the polling configuration of the scenario, so the sentences of
[Configure Polling](#configure-polling) are needed — it fails if the number of polls is not set.
Do not declare an own function with this name.

```kotlin
@When("I wait until the order is shipped")
fun waitUntilShipped() {
    executePollRequestUntilResponseIsEqual(
        httpMethod = HttpMethod.GET,
        authorized = true,
        expectedStatusCode = 200,
        expectedBody = """{"status": "SHIPPED"}"""
    )
}
```

Without a glue base class, use `RestExecutor.poll(...)` — see
[Using the REST core without subclassing](Extending#using-the-rest-core-without-subclassing).
