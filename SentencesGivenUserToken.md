# Setting User(s) and Bearer Tokens

* [Given](#given)
    * [Setting user(s)](#setting-users)
    * [Set the Bearer token dynamically](#set-the-bearer-token-dynamically)
    * [Set the Bearer Token From application.yaml](#set-the-bearer-token-from-applicationyaml)
    * [Define That a Token Without Scopes Should Be Used.](#define-that-a-token-without-scopes-should-be-used)

# Given
## Setting User(s)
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

## Set the Bearer Token Dynamically
To be able to set dynamic bearer token, the following sentence can be used:

```gherkin
Feature: Bearer Token
  Scenario: Set bearer token directly
    Given that the Bearer token is "abcdefg"
```

This sentence is primary looking into the context map, if there is a key with the given value.
If this is not the case, it uses the given string directly as the token.

Please have a look to the examples at: [src/test/resources/features/header/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test/resources/features/header/)


## Set the Bearer Token From application.yaml

This library supports two types of Bearer tokens.

The basic idea is that the `default` token represents a token that is normally used with the application.

The `noscope` token on the other hand represents a token that does not have the required scopes to be allowed to use the application.

This allows a simple configuration in `application.yaml` to store a token for tests with valid access and a token for tests without valid access (e.g. security tests).

*By convention, the library uses the `default` token for all API accesses with the intermediate `an authorized` part.*

### Define That a Token Without Scopes Should Be Used.
```gherkin
Scenario:
  Given that a bearer token without scopes is used
```

With this step it possible to set the token without scope.

Else it uses the default token, which should contain correct `scopes`/`authorities`.

The token has to be configured in the `application.yml` / `application.properties` in the `src/main/test/resources` directory.

The token can be set like:

`application.properties`:
```properties
cucumberTest.authorization.bearerToken.noscope=eyJhbGciOiJI[...]V_adQssw5c
cucumberTest.authorization.bearerToken.default=eyJfgEiooIfS[...]Bs_sadf4de
```

`application.yml`:
```yaml
cucumberTest:
  authorization:
    bearerToken:
      noscope: eyJhbGciOiJI[...]V_adQssw5c
      default: eyJfgEiooIfS[...]Bs_sadf4de
```
