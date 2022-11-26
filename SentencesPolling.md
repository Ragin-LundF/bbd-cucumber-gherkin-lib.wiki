# Polling

* [Introduction](#introduction)
* [Polling with JSON Response File and HTTP Code Check](#polling-with-json-response-file-and-http-code-check)
* [Polling with Direct JSON Response and HTTP Code Check](#polling-with-direct-json-response-and-http-code-check)
* [Polling with HTTP Code Check Only](#polling-with-http-code-check-only)


## Introduction
Polling support combines some `Given` and `When` definitions. For this reason it has its own chapter.

The polling configuration is automatically reset before each scenario.
It can be configured via the background or directly in the scenario.

When the expected HTTP status code and JSON structure has been sent as a response, polling will stop.
This allows an endpoint to be polled until it changes state or fail if the state has not changed during the specified time and retry configuration.

The configuration can be done in to ways.

As a single line configuration:
```gherkin
Scenario: Single line configuration
    Given that a request polls every 1 seconds for 5 times
```

Or as a multiline configuration that supports to specify one of the configurations in the `Background` and the other in the `Scenario` (or to have it more readable).

```gherkin
Scenario: Multiline configuration
    Given that a requests polls every 1 seconds
    And that a requests polls for 5 times
```

The `URL`/`URI` and (if required) body have to be preconfigured. Polling itself does simply use previous set body and path definition.
To execute a request it supports the well known authorized and unauthorized phrases and it supports direct JSON or JSON from file:

## Polling with JSON Response File and HTTP Code Check

Authorized:

```gherkin
Scenario: Authorized request with JSON response file
  Given that a request polls every 1 seconds for 5 times
  And that the API path is "/api/v1/polling"
  When executing an authorized GET poll request until the response code is 200 and the body is equal to file "expected.json"
```

Unauthorized:

```gherkin
Scenario: Unauthorized request with JSON response file
  Given that a request polls every 1 seconds for 5 times
  And that the API path is "/api/v1/polling"
  When executing a GET poll request until the response code is 200 and the body is equal to file "expected.json"
```

## Polling with Direct JSON Response and HTTP Code Check

Authorized:

```gherkin
Scenario: Authorized request with JSON response file
  Given that a request polls every 1 seconds for 5 times
  And that the API path is "/api/v1/polling"
  When executing an authorized GET poll request until the response code is 200 and the body is equal to
    """
    {
      "message": "SUCCESSFUL"
    }
    """
```

Unauthorized:

```gherkin
Scenario: Unauthorized request with JSON response file
  Given that a request polls every 1 seconds for 5 times
  And that the API path is "/api/v1/polling"
  When executing a GET poll request until the response code is 200 and the body is equal to
    """
    {
      "message": "SUCCESSFUL"
    }
    """
```

## Polling with HTTP Code Check Only

Unauthorized:

```gherkin
Scenario: Polling unauthorized until response code is correct with long config
  Given that a requests polls every 1 seconds
  And that a requests polls for 5 times
  And that the API path is "/api/v1/polling"
  When executing a GET poll request until the response code is 200
```

Authorized:

```gherkin
Scenario: Polling authorized until response code is correct with short config
  Given that a request polls every 1 seconds for 5 times
  And that the API path is "/api/v1/pollingAuth"
  When executing an authorized GET poll request until the response code is 200
```

Examples can be found at [src/test/resources/features/polling/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test/resources/features/polling/).
