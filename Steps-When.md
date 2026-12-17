# When — REST Calls

* [HTTP Methods](#http-methods)
* [Previously given URI and body](#previously-given-uri-and-body)
* [URL with previously given body](#url-with-previously-given-body)
* [URL with body from file](#url-with-body-from-file)
* [Previously given URI only (no body)](#previously-given-uri-only-no-body)
* [Direct URL (no body)](#direct-url-no-body)
* [Dynamic URI elements](#dynamic-uri-elements)
* [Form-data POST](#form-data-post)
* [URL-encoded POST](#url-encoded-post)
* [Polling](#polling)

URL paths can be shortened by setting a base path with [Given — Request Setup](Steps-Given#set-base-path-for-urls) before the `When` step.
When the application runs more than one web server, the path also decides which one the call goes to — see [Multiple ports and services](Configuration-Services#multiple-ports-and-services).


## HTTP Methods

All `{httpMethod}` steps accept the following values in place of `{httpMethod}`:

```
GET   POST   PUT   PATCH   DELETE
```

The following examples use `GET` or `POST`, but any of the five methods works in the same position.


---

## Previously given URI and body

```gherkin
When executing a {httpMethod} call with previously given URI and body
When executing an authorized {httpMethod} call with previously given URI and body
```

Executes a request using a URI and body that were both set in preceding `Given` steps.
The `authorized` variant sends a `Bearer` token in the `Authorization` header; the plain variant does not.

**Requires:**
- [Set a URI Path for Later Execution](Steps-Given#set-a-uri-path-for-later-execution)
- [Set a Body from JSON File for Later Execution](Steps-Given#set-a-body-from-json-file-for-later-execution) or [Set a Body Directly for Later Execution](Steps-Given#set-a-body-directly-for-later-execution)

```gherkin
Scenario: Create a user (authorized)
  Given that all file paths are relative to "features/users"
  And that the API path is "/api/v1/users"
  And that the file "request/create_user.json" is used as the body
  When executing an authorized POST call with previously given URI and body
  Then I ensure that the status code of the response is 201

Scenario: Create a resource (no auth)
  Given that the API path is "/api/v1/public/resources"
  And that the body of the request is
    """
    { "name": "My Public Resource" }
    """
  When executing a POST call with previously given URI and body
  Then I ensure that the status code of the response is 201
```


---

## URL with previously given body

```gherkin
When executing a {httpMethod} call to {string} with previously given body
When executing an authorized {httpMethod} call to {string} with previously given body
```

Calls the URL given directly in the sentence, using a body set in a preceding `Given` step.
Simpler than the previous variant when no URI manipulation is needed.

The token used depends on [Define That a Token Without Scopes Should Be Used](Steps-Given-Authentication#define-that-a-token-without-scopes-should-be-used).

**Requires:** [Set a Body from JSON File for Later Execution](Steps-Given#set-a-body-from-json-file-for-later-execution) or [Set a Body Directly for Later Execution](Steps-Given#set-a-body-directly-for-later-execution)

```gherkin
Scenario: Update a user
  Given that the body of the request is
    """
    {
      "firstName": "John",
      "lastName":  "Doe"
    }
    """
  When executing an authorized PUT call to "/api/v1/users/123" with previously given body
  Then I ensure that the status code of the response is 200

Scenario: Update using a file body
  Given that all file paths are relative to "features/users"
  And that the file "request/update_user.json" is used as the body
  When executing an authorized PATCH call to "/api/v1/users/123" with previously given body
  Then I ensure that the status code of the response is 200
```


---

## URL with body from file

```gherkin
When executing a {httpMethod} call to {string} with the body from file {string}
When executing an authorized {httpMethod} call to {string} with the body from file {string}
```

Reads the request body from the given file and calls the URL given inline in the sentence.
The file path respects the base file path set with [Set Base Path for Files](Steps-Given#set-base-path-for-files).

```gherkin
Scenario: Create a user from file (authorized)
  Given that all file paths are relative to "features/users"
  When executing an authorized POST call to "/api/v1/users" with the body from file "request/create_user.json"
  Then I ensure that the status code of the response is 201

Scenario: Submit public data from file (no auth)
  When executing a POST call to "/api/v1/public/submit" with the body from file "absolutePath:shared/request/submit.json"
  Then I ensure that the status code of the response is 200
```

The `absolutePath:` prefix resolves the file from the classpath root, ignoring any base file path set earlier.


---

## Previously given URI only (no body)

```gherkin
When executing a {httpMethod} call with previously given URI
When executing an authorized {httpMethod} call with previously given URI
```

Calls the URI set by `Given that the API path is {string}`, without a request body.
Useful for `GET` and `DELETE` where URI manipulation (e.g. dynamic elements) is needed before execution.

**Requires:** [Set a URI Path for Later Execution](Steps-Given#set-a-uri-path-for-later-execution)

```gherkin
Scenario: Delete a resource
  Given that the API path is "/api/v1/users/123"
  When executing an authorized DELETE call with previously given URI
  Then I ensure that the status code of the response is 204

Scenario: Fetch a resource (no auth)
  Given that the API path is "/api/v1/public/status"
  When executing a GET call with previously given URI
  Then I ensure that the status code of the response is 200
```


---

## Direct URL (no body)

```gherkin
When executing a {httpMethod} call to {string}
When executing an authorized {httpMethod} call to {string}
```

The simplest form — URL inline, no body, no prior setup required.
The `authorized` variant sends a `Bearer` token; the plain variant does not.

The token used depends on [Define That a Token Without Scopes Should Be Used](Steps-Given-Authentication#define-that-a-token-without-scopes-should-be-used).

```gherkin
Scenario: Fetch a list of users
  When executing an authorized GET call to "/api/v1/users"
  Then I ensure that the status code of the response is 200

Scenario: Delete a resource
  When executing an authorized DELETE call to "/api/v1/users/123"
  Then I ensure that the status code of the response is 204

Scenario: Access a public endpoint
  When executing a GET call to "/api/v1/health"
  Then I ensure that the status code of the response is 200
```

Combine with a URL base path to keep the endpoint short:

```gherkin
Feature: Users API

  Background:
    Given that all URLs are relative to "/api/v1/users"

  Scenario: Fetch all users
    When executing an authorized GET call to ""
    Then I ensure that the status code of the response is 200

  Scenario: Fetch a specific user
    When executing an authorized GET call to "/123"
    Then I ensure that the status code of the response is 200
```


---

## Dynamic URI elements

Use these steps when part of the URL is a placeholder that must be filled from a data table at runtime.
The API path must be set as a template using `{placeholderName}` syntax.

**With previously given body:**
```gherkin
When executing a {httpMethod} call with previously given API path, body and these dynamic 'URI Elements' replaced with the 'URI Values'
  | URI Elements  | URI Values |
  | resourceId    | abc-def-gh |
  | subResourceId | xyz-456    |

When executing an authorized {httpMethod} call with previously given API path, body and these dynamic 'URI Elements' replaced with the 'URI Values'
  | URI Elements  | URI Values |
  | resourceId    | abc-def-gh |
  | subResourceId | xyz-456    |
```

**Without body** (note: the unauthorized sentence says `the dynamic`, the authorized one `these dynamic`):
```gherkin
When executing a {httpMethod} call with previously given API path and the dynamic 'URI Elements' replaced with the 'URI Values'
  | URI Elements  | URI Values |
  | resourceId    | abc-def-gh |

When executing an authorized {httpMethod} call with previously given API path and these dynamic 'URI Elements' replaced with the 'URI Values'
  | URI Elements  | URI Values |
  | resourceId    | abc-def-gh |
```

The `URI Values` column is first looked up in `ScenarioContext`. If a matching key is found, the stored value is used; otherwise the literal table value is used.

**Requires (body variant):** [Set a URI Path for Later Execution](Steps-Given#set-a-uri-path-for-later-execution) and [Set a Body from JSON File for Later Execution](Steps-Given#set-a-body-from-json-file-for-later-execution)

**Requires (no-body variant):** [Set a URI Path for Later Execution](Steps-Given#set-a-uri-path-for-later-execution)

```gherkin
Scenario: Update a sub-resource (body from file + dynamic URI)
  Given that all file paths are relative to "features/orders"
  And that the API path is "/api/v1/orders/{orderId}/items/{itemId}"
  And that the file "request/update_item.json" is used as the body
  When executing an authorized PUT call with previously given API path, body and these dynamic 'URI Elements' replaced with the 'URI Values'
    | URI Elements | URI Values |
    | orderId      | order-123  |
    | itemId       | item-456   |
  Then I ensure that the status code of the response is 200

Scenario: Delete a sub-resource (no body, dynamic URI)
  Given that the API path is "/api/v1/orders/{orderId}/items/{itemId}"
  When executing an authorized DELETE call with previously given API path and these dynamic 'URI Elements' replaced with the 'URI Values'
    | URI Elements | URI Values     |
    | orderId      | STORED_ORDER   |
    | itemId       | STORED_ITEM    |
  Then I ensure that the status code of the response is 204
```

In the second example, `STORED_ORDER` and `STORED_ITEM` are keys in `ScenarioContext` set by a previous [Then — Context](Steps-Then-Context) step.

> Using `ScenarioContext` to pass data between scenarios is an [Anti-Pattern](https://cucumber.io/docs/guides/anti-patterns/). Use with deliberate intent, primarily in end-to-end test flows.


---

## Form-data POST

For multipart/form-data requests with optional file attachment.

**Step 1 — store the file to attach (optional):**
```gherkin
Given that the file {string} is stored as {string}
```

**Step 2 — execute the form-data request:**
```gherkin
When executing a form-data POST call to {string} with the fields
  | text-field-key | text-field-value |

When executing an authorized form-data POST call to {string} with the fields
  | text-field-key | text-field-value |
```

The fields are a data table: first column = field name, second column = value. A value that is the
key of a stored file (here `FORM_FILE`) is sent as a file part; the key can be any name.

Since 3.12.0 an empty value cell is sent as an empty form field (`| comment | |`). An empty field name fails the step.

```gherkin
Scenario: Upload a document with metadata (authorized)
  Given that the file "test-document.pdf" is stored as "FORM_FILE"
  When executing an authorized form-data POST call to "/api/v1/documents" with the fields
    | description | Quarterly report |
    | category    | finance          |
    | file        | FORM_FILE        |
  Then I ensure that the status code of the response is 201

Scenario: Submit a form without a file attachment
  When executing a form-data POST call to "/api/v1/contact" with the fields
    | name    | Jane Doe          |
    | email   | jane@example.com  |
    | message | Hello!            |
  Then I ensure that the status code of the response is 200
```

Examples: [bdd-cucumber-gherkin-lib/src/test/resources/features/form_data/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/bdd-cucumber-gherkin-lib/src/test/resources/features/form_data/)


---

## URL-encoded POST

For `application/x-www-form-urlencoded` requests. There is no authorized variant.

```gherkin
When executing a url-encoded POST call to {string} with the fields
  | Key | Value |
```

The data table needs the header row `| Key | Value |`. Keys and values are looked up in `ScenarioContext`
first. A row with an empty value is not sent.

```gherkin
Scenario: Post url-encoded fields
  When executing a url-encoded POST call to "/api/v1/urlencoded" with the fields
    | Key         | Value      |
    | identifier  | MY-ID      |
    | fileContext | MY-CONTEXT |
  Then I ensure that the status code of the response is 201
```

Examples: [bdd-cucumber-gherkin-lib/src/test/resources/features/form_data/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/bdd-cucumber-gherkin-lib/src/test/resources/features/form_data/)


---

## Polling

See [When — Polling](Steps-When-Polling) for steps that repeatedly call an endpoint until an expected status code or response body is received.
