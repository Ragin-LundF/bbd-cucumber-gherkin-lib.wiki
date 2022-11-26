# Welcome to the bbd-cucumber-gherkin-lib wiki!

## Basics

Here the possibilities for the configuration of the Cucumber BDD library are described.
This includes things like:

- Default token configuration
- HTTP base path setup
- Proxy support
- SSL verification
- Database-less configuration

* [[Installation]]
* [[Configuration and Integration|Configuration]]
* [[Database / Databaseless Support|DatabaseSupport]]
* [[Sentence Concept|SentenceConcept]]


## Comparison and extension with JSON-Unit

Answers can be validated with the help of JSON-Unit.
In addition, there is the possibility to use matchers to simplify complex or repetitive validations or to make them more readable.

* [[JSON-Unit Matcher Support / Customize JSON-Unit Matcher|JsonUnitMatcherSupport]]

Partly there is a requirement to be more flexible with JSON responses, such as:

- Ignore additional fields in the response
- Ignore sorting of arrays
- Ignore additional array elements

This can be achieved using annotations or sentences.

* [[JSON-Unit Configuration to Ignore Elements/Array/Order|JsonValidationConfiguration]]

## Sentences

* [[Database Related Sentences|SentencesDatabase]]
* [[Definition and Comparing Dates with Sentences|SentencesDates]]

