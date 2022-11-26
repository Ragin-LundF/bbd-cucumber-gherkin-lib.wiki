# Header Manipulation

* [Given](#given)
    * [Simple Manipulation](#simple-manipulation)
    * [Prefix for Header Manipulation](#prefix-for-header-manipulation)


# Given
The paths that are used here can be shortened by set a base URL path with [[Set Base Path for URLs|SentencesGivenRequestPreparation#set-base-path-for-urls]] with a `Given` step before.

## Simple Manipulation
```gherkin
Scenario:
  Given I set the header {string} to {string}
```

This sentence allows adding or manipulating headers.
The first argument is the header name and the second the header value.

## Prefix for Header Manipulation
```gherkin
Scenario: Add custom header with prefix
  Given I set the header "X-My-Custom-Header" to "ABC_DEF" prefixed by "PRE_"
```

This sets the header `X-My-Custom-Header` to the value of `ABC_DEF` with the prefix `PRE_`.
The prefix and the value can be also a variable name from the context.

Please have a look to the examples at: [src/test/resources/features/header/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test/resources/features/header/)

