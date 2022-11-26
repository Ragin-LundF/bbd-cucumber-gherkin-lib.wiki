# Welcome to the bbd-cucumber-gherkin-lib wiki!

## Basics

Here the possibilities for the configuration of the Cucumber BDD library are described.
This includes things like:

1. Default token configuration
2. HTTP base path setup
3. Proxy support
4. SSL verification
5. Database-less configuration

* [[Installation]]
* [[Configuration and Integration|Configuration]]
* [[Database / Databaseless Support|DatabaseSupport]]
* [[Sentence Concept|SentenceConcept]]


## Comparison and extension with JSON-Unit

Answers can be validated with the help of JSON-Unit.
In addition, there is the possibility to use matchers to simplify complex or repetitive validations or to make them more readable.

* [[JSON-Unit Matcher Support / Customize JSON-Unit Matcher|JsonUnitMatcherSupport]]

Partly there is a requirement to be more flexible with JSON responses, such as:

1. Ignore additional fields in the response
2. Ignore sorting of arrays
3. Ignore additional array elements

This can be achieved using annotations or sentences.

* [[JSON-Unit Configuration to Ignore Elements/Array/Order|JsonValidationConfiguration]]

## Sentences

### Common

* [[Database Related Sentences|SentencesDatabase]]
* [[Definition and Comparing Dates with Sentences|SentencesDates]]

### Given Sentences

`Given` sentences are intended to "take something for granted", i.e. to make preparations so that the actual test can be performed successfully afterwards.

As a rule, they are always the first step.

The "natural order" of Cucumber tests is `Given` -> `When` -> `Then`.

* [[Setting User(s) and Bearer Tokens|SentencesGivenUserToken]]
* [[Set Base Path for Request/Result/Database Files|SentencesGivenFilePaths]]
* [[Prepare and Reset the Context and set Static Values|SentencesGivenContextPreparation]]
* [[REST URL and Request Body Preparation|SentencesGivenRequestPreparation]]

### When Sentences

`When` sentences are primarily intended to perform something.
That is, the majority of the `When` assigned records execute the calls to an API that were passed by `Given` records.

However, there are also some sentences that are defined here as `When`, but could theoretically also be assigned to `Given`.
These include all sentences beginning with `I set`.

Such sentences usually manipulate the validations prepared by `Given` and are thus rather executive in nature, which is why they are listed here.
In the end, however, it is rather a matter of taste which prefix one uses for them.

* [[Header Manipulation|SentencesWhenHeaderManipulation]]
