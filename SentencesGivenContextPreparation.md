# Prepare and Reset the Context and set Static Values

* [Introduction](#introduction)
* [Given](#given)
    * [Set a Static Value to the Context](#set-a-static-value-to-the-context)
    * [Set Multiple Static Values to the Context](#set-multiple-static-values-to-the-context)

# Introduction

It can often be helpful to write fixed values into the context in advance.
Especially when it comes to longer values that are repeated several times.

These can then be replaced in the tests by shorter keys from the context.

# Given
## Set a Static Value to the Context
```gherkin
Scenario: Test with static key/value added to the context
    Given that the context contains the key "staticKey" with the value "staticValue" 
    And that the API path is "/api/v1/${staticKey}/myApi"
    When executing a GET call with previously given URI
```

or use it in an outline scenario:

```gherkin
Scenario Outline: Test with static key/value added to the context in an outline scenario
        Given that the context contains the key "<staticKey>" with the value "<staticValue>"
        And that the API path is "/api/v1/${staticURLElement}"
        When executing a GET call with previously given URI
    Examples:
        | staticKey        | staticValue |
        | staticURLElement | resourceA   |
        | staticURLElement | resourceB   |
        | staticURLElement | resourceC   |
```

It adds the key/value pairs to the context. Please ensure, that those static values are unique to avoid overwriting them in later steps.

### Set Multiple Static Values to the Context
```gherkin
Scenario: Test with static key/value added to the context via table
    Given that the context contains the following 'key' and 'value' pairs
      | staticFirstElement  | resourceA |
      | staticSecondElement | resourceB |
    And that the API path is "/api/v1/${staticFirstElement}/${staticSecondElement}"
    When executing a GET call with previously given URI
```

It adds the key/value pairs to the context. Please ensure, that those static values are unique to avoid overwriting them in later steps.


## Reset the scenario context

```gherkin
Scenario: Reset the scenario context
    Given that the stored data in the scenario context map has been reset
```

Reset the context state map and remove all custom entries.


## Reset the currrent request body

```gherkin
Scenario: Reset the current request body
    Given that the request body in the scenario context map has been reset
```

Reset the current request body from the context.
This is useful when a scenario contains multiple executions like this:

```gherkin
Scenario: Example of multiple executions and reset
  Given that the body of the request is
  """
      {
        "example": "Test"
      }
      """
  When executing an authorized POST call to "/api/v1/myendpoint" with previously given body
  Then I ensure that the status code of the response is 201
  And I store the string of the field "resourceId" in the context "RESOURCE_ID" for later usage
  Given that the request body in the scenario context map has been reset
  
  When executing an authorized GET call to "/api/v1/myendpoint/${RESOURCE_ID}"
  Then I ensure that the status code of the response is 200
```

