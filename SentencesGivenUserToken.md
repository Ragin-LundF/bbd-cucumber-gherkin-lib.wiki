# Setting User(s) and Bearer Tokens

* [Given](#given)
    * [Setting user(s)](#setting-users)
    * [Set the Bearer token dynamically](#set-the-bearer-token-dynamically)

# Given
## Setting user(s)
With the following sentence it is possible to define multiple users:
```gherkin
Feature: User features
  Background:
    Given that the following users and tokens are existing
    | john_doe    | my_auth_token_for_john_doe    |
    | johana_doe  | my_auth_token_for_johana_doen |
```

Now every scenario in this feature can use the user with:
```gherkin
  Scenario: Using authorized user john_doe
    Given that the user is "john_doe"
```

The library selects the right token from the given list and executes the calls with this user.
It is also possible to define both in the `Background` specification. Then all tests will have this user as default:

```gherkin
Feature: User features in global context
  Background:
    Given that the following users and tokens are existing
    | john_doe    | my_auth_token_for_john_doe    |
    And that the user is "john_doe"
```

Please have a look to the examples at: [src/test/resources/features/user/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test/resources/features/user/)

## Set the Bearer token dynamically
To be able to set dynamic bearer token, the following sentence can be used:

```gherkin
Feature: Bearer Token
  Scenario: Set bearer token directly
    Given that the Bearer token is "abcdefg"
```

This sentence is primary looking into the context map, if there is a key with the given value.
If this is not the case, it uses the given string directly as the token.

Please have a look to the examples at: [src/test/resources/features/header/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test/resources/features/header/)
