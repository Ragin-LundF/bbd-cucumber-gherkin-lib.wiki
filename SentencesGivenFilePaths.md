# Set Base Path for Request/Result/Database Files

* [Introduction](#introduction)
* [Given](#given)
    * [Set Base Path for Shorter File Definition](#set-base-path-for-shorter-file-definition)


# Introduction

Sets an internal `base file path` for all files in the `Scenario` or `Background`.
It is used for:
* Request files
* Response files (for compare)
* Database query files (`.sql`)
* Database CSV result files (`.csv`)


# Given
## Set Base Path for Shorter File Definition

```gherkin
Background:
  Given that all file paths are relative to {string}
```

or for a special `Scenario`:
```gherkin
Scenario:
  Given that all file paths are relative to {string}
```

It is recommended that the base path is set in the `Background` area of a `.feature` file to set it globally.
This saves tedious refactoring, should it ever change.

Only for special cases it is recommended to use this set in a `Scenario`.

If files are used in other sentences afterwards, the file only has to be specified above this path.
