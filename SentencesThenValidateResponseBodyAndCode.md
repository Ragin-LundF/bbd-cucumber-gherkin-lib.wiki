# Validate Response Body and HTTP Code

* [Then](#then)
    * [Validate HTTP response code](#validate-http-response-code)
    * [Validate Response Body with JSON File](#validate-response-body-with-json-file)
    * [Validate Response Body with Given String](#validate-response-body-with-given-string)
    * [Validate Response HTTP Code and Body Together](#validate-response-http-code-and-body-together)
    * [Validate Response HTTP Code and Body Together with a JSON File](#validate-response-http-code-and-body-together-with-a-json-file)
    * [Validate Only Special Fields of the Response Body](#validate-only-special-fields-of-the-response-body)
      * [Validation of One Field](#validation-of-one-field)
      * [Validation of Multiple Fields](#validation-of-multiple-fields)
    * [Examples](#examples)

# Then
## Validate HTTP response code
```gherkin
Scenario:
  Then I ensure that the status code of the response is {int}
```

Validates, that the response is the expected HTTP code (e.g. `200`).

## Validate Response Body with JSON File
```gherkin
Scenario:
  Then I ensure that the body of the response is equal to the file {string}
```

Validates, that the body of the response is equal to the given file.
Like mentioned above, this file can contain [JSON Unit](https://github.com/lukas-krecan/JsonUnit) syntax for dynamic field validation.

## Validate Response Body with Given String
```gherkin
Scenario:
  Then I ensure that the body of the response is equal to
    """
    {
      "field": "value",
    }
    """
```

In this case, the JSON is written directly under the sentence and enclosed in three double quotation marks.
Here it is also possible to use [JSON Unit](https://github.com/lukas-krecan/JsonUnit) syntax to validate dynamic elements.

## Validate Response HTTP Code and Body Together
```gherkin
Scenario:
  Then I ensure that the response code is 201 and the body is equal to
    """
    {
      "field": "value",
    }
    """
```

In this case, the response status code is part of the sentence, and the JSON is written directly under the sentence and enclosed in three double quotation marks.
Here it is also possible to use [JSON Unit](https://github.com/lukas-krecan/JsonUnit) syntax to validate dynamic elements.

## Validate Response HTTP Code and Body Together with a JSON File
```gherkin
Scenario:
  Then I ensure that the response code is 200 and the body is equal to the file "response.json"
```

In this case, the response status code, and the JSON file are written together in one sentence.
Here it is also possible to use [JSON Unit](https://github.com/lukas-krecan/JsonUnit) syntax to validate dynamic elements.


## Validate Only Special Fields of the Response Body

These sentences compare only one specified field of the answer.
The field can be a JSON path. The library checks if it starts with `$.`.
If it does not start with `$.` it will be added internally.

To test if a field is NOT present, the reserved word `@bdd_lib_not_exist` can be used as the value.

To test if a value is NOT the expected value, the reserved word `@bdd_lib_not ` can be used to negate the comparison.
It is not possible to use a `!` as a negation prefix, because it can also be a valid result.

The library also tries to resolve the value from the context map.
If nothing was found, the original value is used.

It is also possible to use JSON-Matcher (user-defined and bdd-cucumber-lib).
These are written with the notation `${json-unit.matches:isUUID}` (as an example for the UUID-Matcher).

**_ATTENTION: Only unparameterized custom matchers or bdd lib-matchers can be used for field validation!_**

### Validation of One Field
```gherkin
  Scenario: Validate field of the body
    Then I ensure that the body of the response contains a field "list[0]" with the value "First"
    And I ensure that the body of the response contains a field "$.list[1]" with the value "Second"
    Then I ensure that the body of the response contains a field "shouldNotExist" with the value "@bdd_lib_not_exist"
```

### Validation of Multiple Fields
```gherkin
  Scenario: Validate multiple fields
    And I ensure that the body of the response contains the following fields and values
    | string           | is a string                 |
    | number           | 12                          |
    | uuid             | ${json-unit.matches:isUUID} |
    | $.number         | @bdd_lib_not 15             |
    | list             | ["First","Second"]          |
    | list[0]          | First                       |
    | $.list[0]        | BDD_TEST_LIST_FIRST_ELEMENT |
    | $.list[1]        | Second                      |
    | object.firstname | John                        |
    | object.lastname  | Doe                         |
    | shouldNotExist   | @bdd_lib_not_exist          |
```

In this case, the fields that should be compared can be given as a data table map.
The first column is the field name, the second the expected value.


## Examples
Find examples for this feature under: [src/test/resources/features/body_validation/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test/resources/features/body_validation/).
