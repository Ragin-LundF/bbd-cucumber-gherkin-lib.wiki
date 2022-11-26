# REST URL and Request Body Preparation

* [Given](#given)
    * [Set Base Path for URLs](#set-base-path-for-urls)
    * [Set a URI Path for Later Execution](#set-a-uri-path-for-later-execution)
    * [Set a Body from JSON File for Later Execution](#set-a-body-from-json-file-for-later-execution)
    * [Set a Body Directly for Later Execution](#set-a-body-directly-for-later-execution)
    * [Body Manipulation](#body-manipulation)
      * [bdd_lib_numbers](#bdd_lib_numbers)
      * [bdd_lib_uuid](#bdd_lib_uuid)

# Given

## Set Base Path for URLs
```gherkin
Scenario:
  Given that all URLs are relative to {string}
```

Sets an internal `base URL path` for all URLs in the `Scenario` or `Feature`.
This is very useful to avoid repeating e.g. `/api/v1/myapitotest` before every concrete endpoint.

It is also possible to use placeholders with `${placeholder}` syntax. They will be replaced from the context.

## Set a URI Path for Later Execution
```gherkin
Scenario:
  Given that the API path is {string}
```
This sets a URI, path which can be executed later.
It is required to use this `Given`/`And` step in cases when it is necessary to manipulate e.g. dynamic elements in the URI.

## Set a Body from JSON File for Later Execution
```gherkin
Scenario:
  Given that the file {string} is used as the body
```

This sets the JSON file for the body for later execution.
It is required to use this `Given` step in cases when it is necessary to manipulate e.g. dynamic elements in the URI.

## Set a Body Directly for Later Execution
```gherkin
Scenario:
  Given that the body of the request is
    """
    {
      "key": "value"
    }
    """
```

This sets the JSON body for later execution.
It is required to use this `Given` step in cases when it is necessary to manipulate e.g. dynamic elements in the URI.

## Body Manipulation

**This requires to set the body before in a `Given` sentence!**

```gherkin
Scenario:
  Given I set the value of the previously given body property {string} to {string}
```

This can manipulate a previously given body by exchanging a JSON element with the given value.

The property can be a single string or a JSON path. JSON paths can be written directly as `mystructure.myarray[0].element` or
with the JSON path notation `$.mystructure.myarray[0].element`.

### bdd_lib_numbers
If a numeric value is needed, it is possible to use the reserved word `bdd_lib_numbers` in the value fields like this:
```gherkin
Scenario:
  Given I set the value of the previously given body property "mynumber" to "4 bdd_lib_numbers"
```

This sets the field `mynumber` to `1234`. The first number is then the number of how many numbers should be used.
With the `bdd_lib_numbers` it creates a number that repeats `1234567890` until the limit is reached (or cuts it off before).

### bdd_lib_uuid
This reserved word creates a random uuid for the field.
