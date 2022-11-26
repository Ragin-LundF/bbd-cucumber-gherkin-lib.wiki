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

Some short hints before we start with the details:

* If a path contains a template placeholder with `${}` like `${elementFromContext}` the library tries to replace this with `elementFromContext` in the context, if it exists.

* Files can be added as relative path to a previously given base path or with an "absolute" path with the prefix `absolutePath:`. In the last case the system is using the base classpath as root.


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
* [[Header Manipulation|SentencesGivenHeaderManipulation]]
* [[REST URL and Request Body Preparation|SentencesGivenRequestPreparation]]

### When Sentences

`When` sentences are primarily intended to perform something.
That is, the majority of the `When` assigned records execute the calls to an API that were passed by `Given` records.


* [[Sentences for Calling REST Requests|SentencesWhenExecuteRestCall]]
  * [[Polling|SentencesPolling]]

### Then Sentences

The `Then` sentences are for evaluation after something has been executed with `When`.

* [[Wait Before Continue With Steps (Sleep)|SentencesThenWait]]
* [[Validate Response Headers|SentencesThenValidateResponseHeaders]]
* [[Validate Response Body and HTTP Code|SentencesThenValidateResponseBodyAndCode]]
* [[Validate Performance and Execution Time|SentencesThenValidateExecutionTime]]
* [[Read from a Response and Set It To a Scenario Context|SentencesThenSetResponseElementsToContext]]
