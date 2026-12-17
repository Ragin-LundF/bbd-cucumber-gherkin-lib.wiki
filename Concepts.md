# Concepts

## Sentence conventions

The library defines a consistent prefix for each Gherkin step type to make IDE auto-complete useful:

| Step    | Sentence starts with    | Purpose             |
|---------|-------------------------|---------------------|
| `Given` | `that` or `I set`       | Prepare something   |
| `When`  | `executing a`           | Do something        |
| `Then`  | `I ensure` or `I store` | Validate something  |

## Use `And` / `But` instead of repeating the keyword

Gherkin offers `And` and `But` as aliases for any step type. Every library sentence works with them.

Instead of:
```gherkin
Scenario:
  Given that something was done
  Given that something else was done
  Given that something more was done
```

Write:
```gherkin
Scenario:
  Given that something was done
  And that something else was done
  And that something more was done
```

This reads more naturally and matches Gherkin best practices.

## ScenarioContext

`ScenarioContext` (also called `ScenarioStateContext`) is a key/value map that lives for the duration of one scenario.
It is the primary mechanism for passing data between steps — for example, storing an ID from a `POST` response and using it in a subsequent `GET`.

Values are written to the context by:
- [Given — Context](Steps-Given-Context) sentences (`that the context contains the key … with the value …`)
- [Then — Context](Steps-Then-Context) sentences (`I store the string of the field … in the context …`)
- Predefined values in `application.yml` (see [Configuration](Configuration))

Values are read from the context automatically anywhere a step accepts a `{string}` argument —
if the string matches a key in the context, the stored value is substituted.

The same substitution works inside path templates using `${key}` syntax:
```gherkin
When executing an authorized GET call to "/api/v1/users/${CREATED_USER_ID}"
```

Since 4.1.0 `${key}` also works in request and expected response bodies — see
[Context placeholders in strings](#context-placeholders-in-strings).

The selected [service](Steps-Given#select-the-target-service) and the selected
[REST client](Steps-Given#select-the-rest-client) are reset before every scenario.

> **Parallel scenarios are not supported.** The context is global and shared by all scenarios, so keep
> `cucumber.execution.parallel.enabled` off.

## File paths

Steps that reference files (request bodies, expected response JSON, SQL queries, CSV files) support two forms:

**Relative to the base file path** (recommended):
```gherkin
Background:
  Given that all file paths are relative to "features/users"

Scenario:
  Then I ensure that the body of the response is equal to the file "expected/user.json"
  # resolves to: features/users/expected/user.json on the test classpath
```

**Absolute from the classpath root** — prefix with `absolutePath:`:
```gherkin
Then I ensure that the body of the response is equal to the file "absolutePath:shared/expected/user.json"
```

Set the base path in `Background` so it applies to all scenarios in the feature and only needs to change in one place.

## URL base path

Similarly, a base URL path avoids repeating the common prefix on every `When` step:
```gherkin
Background:
  Given that all URLs are relative to "/api/v1/users"

Scenario:
  When executing an authorized GET call to "/${USER_ID}"
  # calls /api/v1/users/<value of USER_ID from context>
```

## Context placeholders in strings

Any string argument — URL paths, body field values, header values — is checked against the context map first.
If the argument exactly matches a context key, the stored value is used instead of the literal string.

For URL paths, use `${key}` template syntax for inline substitution:
```gherkin
When executing an authorized GET call to "/api/v1/${TENANT_ID}/resources/${RESOURCE_ID}"
```

### `${KEY}` in bodies

> **Added in 4.1.0.**

`${KEY}` is also replaced by the context value of `KEY` in:

- **request bodies** — inline, from a file, and edited with the
  [set-property sentences](Steps-Given#body-manipulation)
- **expected response bodies** — inline, from a file, and in the [poll sentences](Steps-When-Polling)

```gherkin
Then I store the string of the field "$.id" in the context "CUSTOMER_ID" for later usage
Given that the context contains the key "AMOUNT" with the value "42"
And that the body of the request is
"""
{ "customerId": "${CUSTOMER_ID}", "amount": ${AMOUNT} }
"""
When executing an authorized POST call to "/api/v1/orders" with previously given body
Then I ensure that the body of the response is equal to
"""
{ "id": "${json-unit.ignore}", "customerId": "${CUSTOMER_ID}" }
"""
```

Rules:

- **Plain text replacement.** Write the quotes yourself: `"${KEY}"` for strings, `${KEY}` for numbers.
  The set-property sentences need valid JSON, so use only quoted placeholders in a body you edit with them.
- Values are **not JSON-escaped** and **not replaced again**: a value that contains `${OTHER}` is
  inserted as it is.
- **Unknown keys stay unchanged**, so `${json-unit.ignore}` and the other
  [JSON-Unit](JSON-Unit) expressions keep working — as long as no context key has that name.
- A request body is resolved **when it is sent**. The stored body keeps its placeholders, a later call
  uses the current values, and the request log shows the resolved body.
- Form-data and url-encoded requests are not affected.
