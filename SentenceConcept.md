# Sentence Concept

This library defines a set of sentences and tries to harmonize them and provide a context-related beginning of sentences.
This is very helpful for IDEs with code completion.

| Step     | Sentence start          | Main usage          |
|----------|-------------------------|---------------------|
| `Given`  | `that` or `I set`       | Prepare something   |
| `When`   | `executing a`           | Do something        |
| `Then`   | `I ensure` or `I store` | Validate something  |

There are a lot of examples in the [src/test](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test) directory.


## JSONUnit extensions for better testing of JSON responses

To compare and validate JSON responses, JSONUnit is used.

Also included in the library are some extensions that make it possible to write more readable validations in JSON for example:

- Date validator
- UUID validator
- ...

To learn more about JSONUnit integration and the ability to extend and write your own validators, see [[JSON-Unit Matcher Support / Customize JSON-Unit Matcher|JsonUnitMatcherSupport]].

# Steps Structure
It is a best-practice to not use syntax like this:

```gherkin
Scenario:
  Given that something was done
  Given that something else was done
  Given that something more was done
```

For that `Gherkin` offers `Steps` like `And` to make the definition more readable. In general every sentence can be reused with another `Step`.
It is recommended to follow the basic definition like described under [Sentence Concept](#sentence-concept).

This transforms the upper example to:

```gherkin
Scenario:
  Given that something was done
  And that something else was done
  And that something more was done
```

This sounds much better, didn't it?
