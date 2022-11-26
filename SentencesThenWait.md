# Wait Before Continue With Steps (Sleep)

* [Then](#then)
    * [Wait for Some ms](#wait-for-some-ms)

# Then

## Wait for Some ms
Sometimes it is required to wait for some time (e.g. for backend processing).
With the following set you can wait a certain time before continuing.

_Since such waits often involve waiting for asynchronous processes to terminate, they are primarily associated with `Then` sentences._

```gherkin
  Scenario: Wait for something
    Then I wait for 1000 ms
```

Examples at:
[src/test/resources/features/performance/performance.feature](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test/resources/features/performance/performance.feature)

