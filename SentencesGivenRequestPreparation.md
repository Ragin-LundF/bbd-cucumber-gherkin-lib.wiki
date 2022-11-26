# REST URL and Request Body Preparation

* [Given](#given)
    * [Set Base Path for URLs](#set-base-path-for-urls)
    * [Set a URI Path for Later Execution](#set-a-uri-path-for-later-execution)
    * [Set a Body from JSON File for Later Execution](#set-a-body-from-json-file-for-later-execution)
    * [Set a Body Directly for Later Execution](#set-a-body-directly-for-later-execution)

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
