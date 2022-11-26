# Validate Performance and Execution Time


* [Then](#then)
    * [Validate Execution Time of Requests](#validate-execution-time-of-requests)

# Then
## Validate Execution Time of Requests
```gherkin
Scenario:
  Then I ensure that the execution time is less than {long} ms
```

Validates, that the execution of the Scenario has taken less than [n] ms.

Please have a look to the examples at: [src/test/resources/features/performance/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test/resources/features/performance/).
