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
