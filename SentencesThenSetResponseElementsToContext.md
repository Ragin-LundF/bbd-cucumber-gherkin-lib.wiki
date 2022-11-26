# Read from a Response and Set It To a Scenario Context

* [Then](#then)
    * [Read from a Response and Set It To a Scenario Context](#read-from-a-response-and-set-it-to-a-scenario-context)

# Then

## Read from a Response and Set It To a Scenario Context

These sentences basically do the same as the variant from the `Given` section ([[Prepare and Reset the Context and set Static Values|SentencesGivenContextPreparation]]).
However, it evaluates a response JSON and writes the content of an element into the context instead of a predefined value.


```gherkin
Scenario:
  Then I store the string of the field {string} in the context {string} for later usage
```

**Attention: This is an [Anti-Pattern](https://cucumber.io/docs/guides/anti-patterns/)!**

This can be used to write the value of a JSON element of the response to a context that is available through the `Feature` or other `Scenarios`.

Use this with caution, because at the point where the element is reused, the `Scenario` is hard coupled to this `Step` which ultimately makes it not executable as single `Step`.
On the other hand, this can be useful to support cross-`Features` testing with dynamic values for end-to-end testing.
