# All Steps — Quick Reference

A flat table of every step signature in the library. Jump to: [Given](#given) · [When](#when) · [Then](#then)

`{httpMethod}` can be: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.  
`📎` = requires a data table or doc-string body. See the linked page for the exact shape.

The security steps need the separate `bdd-cucumber-gherkin-lib-security` module — see
[Security Scan (DAST)](Security-Scan). A suite that is not Cucumber drives the same scan through
[Security Scan without Cucumber](Security-Scan-Core).

The CVE steps need the separate `bdd-cucumber-gherkin-lib-security-cve` module — see
[CVE Scan of the Dependencies](CVE-Scan). A suite that is not Cucumber uses
[CVE Scan without Cucumber](CVE-Scan-Core).

## Given

| Step | Details |
|------|---------|
| `that the following users and tokens are existing` 📎 | [Given — Authentication](Steps-Given-Authentication#setting-users) |
| `that the user is {string}` | [Given — Authentication](Steps-Given-Authentication#setting-users) |
| `that the Bearer token is {string}` | [Given — Authentication](Steps-Given-Authentication#set-the-bearer-token-dynamically) |
| `that a bearer token without scopes is used` | [Given — Authentication](Steps-Given-Authentication#define-that-a-token-without-scopes-should-be-used) |
| `that all URLs are relative to {string}` | [Given — Request Setup](Steps-Given#set-base-path-for-urls) |
| `that the API path is {string}` | [Given — Request Setup](Steps-Given#set-a-uri-path-for-later-execution) |
| `that the file {string} is used as the body` | [Given — Request Setup](Steps-Given#set-a-body-from-json-file-for-later-execution) |
| `that the body of the request is` 📎 | [Given — Request Setup](Steps-Given#set-a-body-directly-for-later-execution) |
| `I set the value of the previously given body property {string} to {string}` | [Given — Request Setup](Steps-Given#body-manipulation) |
| `that all file paths are relative to {string}` | [Given — Request Setup](Steps-Given#set-base-path-for-files) |
| `I set the header {string} to {string}` | [Given — Request Setup](Steps-Given#simple-header-manipulation) |
| `I set the header {string} to {string} prefixed by {string}` | [Given — Request Setup](Steps-Given#prefix-for-header-manipulation) |
| `that the service {string} is used` | [Given — Request Setup](Steps-Given#select-the-target-service) |
| `that the REST client {string} is used` | [Given — Request Setup](Steps-Given#select-the-rest-client) |
| `that the context contains the key {string} with the value {string}` | [Given — Context](Steps-Given-Context#set-a-static-value-to-the-context) |
| `that the context contains the following 'key' and 'value' pairs` 📎 | [Given — Context](Steps-Given-Context#set-multiple-static-values-to-the-context) |
| `that the stored data in the scenario context map has been reset` | [Given — Context](Steps-Given-Context#reset-the-scenario-context) |
| `that the request body in the scenario context map has been reset` | [Given — Context](Steps-Given-Context#reset-the-current-request-body) |
| `that the response JSON can contain arrays with extra elements` | [JSON-Unit](JSON-Unit#ignore-extra-array-elements) |
| `that the response JSON can contain arrays in different order` | [JSON-Unit](JSON-Unit#ignore-array-order) |
| `that the response JSON can contain extra fields` | [JSON-Unit](JSON-Unit#ignore-extra-fields) |
| `that a request polls every {int} seconds for {int} times` | [When — Polling](Steps-When-Polling#configure-polling) |
| `that a requests polls every {int} seconds` | [When — Polling](Steps-When-Polling#configure-polling) |
| `that a requests polls for {int} times` | [When — Polling](Steps-When-Polling#configure-polling) |
| `that a date {int} days in the past is stored as {string}` | [Common — Dates](Steps-Common-Dates) |
| `that a date {int} months in the past is stored as {string}` | [Common — Dates](Steps-Common-Dates) |
| `that a date {int} years in the past is stored as {string}` | [Common — Dates](Steps-Common-Dates) |
| `that a date {int} days in the future is stored as {string}` | [Common — Dates](Steps-Common-Dates) |
| `that a date {int} months in the future is stored as {string}` | [Common — Dates](Steps-Common-Dates) |
| `that a date {int} years in the future is stored as {string}` | [Common — Dates](Steps-Common-Dates) |
| `that the database was initialized with the liquibase file {string}` | [Common — Database](Steps-Common-Database) |
| `that the SQL statements from the SQL file {string} was executed` | [Common — Database](Steps-Common-Database) |
| `that a proxy with host {string} and port {string} is configured` | [Configuration — HTTP Client](Configuration-HTTP-Client#runtime-proxy) |
| `that the file {string} is stored as {string}` | [When — REST Calls](Steps-When#form-data-post) |

## When

| Step | Details |
|------|---------|
| `executing a {httpMethod} call with previously given URI and body` | [When — REST Calls](Steps-When) |
| `executing an authorized {httpMethod} call with previously given URI and body` | [When — REST Calls](Steps-When) |
| `executing a {httpMethod} call to {string} with previously given body` | [When — REST Calls](Steps-When) |
| `executing an authorized {httpMethod} call to {string} with previously given body` | [When — REST Calls](Steps-When) |
| `executing a {httpMethod} call to {string} with the body from file {string}` | [When — REST Calls](Steps-When) |
| `executing an authorized {httpMethod} call to {string} with the body from file {string}` | [When — REST Calls](Steps-When) |
| `executing a {httpMethod} call with previously given URI` | [When — REST Calls](Steps-When) |
| `executing an authorized {httpMethod} call with previously given URI` | [When — REST Calls](Steps-When) |
| `executing a {httpMethod} call to {string}` | [When — REST Calls](Steps-When) |
| `executing an authorized {httpMethod} call to {string}` | [When — REST Calls](Steps-When) |
| `executing a {httpMethod} call with previously given API path, body and these dynamic 'URI Elements' replaced with the 'URI Values'` 📎 | [When — REST Calls](Steps-When#dynamic-uri-elements) |
| `executing an authorized {httpMethod} call with previously given API path, body and these dynamic 'URI Elements' replaced with the 'URI Values'` 📎 | [When — REST Calls](Steps-When#dynamic-uri-elements) |
| `executing a {httpMethod} call with previously given API path and the dynamic 'URI Elements' replaced with the 'URI Values'` 📎 | [When — REST Calls](Steps-When#dynamic-uri-elements) |
| `executing an authorized {httpMethod} call with previously given API path and these dynamic 'URI Elements' replaced with the 'URI Values'` 📎 | [When — REST Calls](Steps-When#dynamic-uri-elements) |
| `executing a form-data POST call to {string} with the fields` 📎 | [When — REST Calls](Steps-When#form-data-post) |
| `executing an authorized form-data POST call to {string} with the fields` 📎 | [When — REST Calls](Steps-When#form-data-post) |
| `executing a url-encoded POST call to {string} with the fields` 📎 | [When — REST Calls](Steps-When#url-encoded-post) |
| `executing a {httpMethod} poll request until the response code is {int}` | [When — Polling](Steps-When-Polling) |
| `executing an authorized {httpMethod} poll request until the response code is {int}` | [When — Polling](Steps-When-Polling) |
| `executing a {httpMethod} poll request until the response code is {int} and the body is equal to file {string}` | [When — Polling](Steps-When-Polling) |
| `executing an authorized {httpMethod} poll request until the response code is {int} and the body is equal to file {string}` | [When — Polling](Steps-When-Polling) |
| `executing a {httpMethod} poll request until the response code is {int} and the body is equal to` 📎 | [When — Polling](Steps-When-Polling) |
| `executing an authorized {httpMethod} poll request until the response code is {int} and the body is equal to` 📎 | [When — Polling](Steps-When-Polling) |

## Then

| Step | Details |
|------|---------|
| `I ensure that the status code of the response is {int}` | [Then — Validation](Steps-Then-Validation) |
| `I ensure that the body of the response is equal to the file {string}` | [Then — Validation](Steps-Then-Validation) |
| `I ensure that the body of the response is equal to` 📎 | [Then — Validation](Steps-Then-Validation) |
| `I ensure that the response code is {int} and the body is equal to` 📎 | [Then — Validation](Steps-Then-Validation) |
| `I ensure that the response code is {int} and the body is equal to the file {string}` | [Then — Validation](Steps-Then-Validation) |
| `I ensure that the body of the response contains a field {string} with the value {string}` | [Then — Validation](Steps-Then-Validation#validate-only-specific-fields) |
| `I ensure that the body of the response contains the following fields and values` 📎 | [Then — Validation](Steps-Then-Validation#validate-only-specific-fields) |
| `I ensure, that the header {string} is equal to {string}` | [Then — Validation](Steps-Then-Validation#validate-response-http-header) |
| `I ensure that the execution time is less than {long} ms` | [Then — Timing](Steps-Then-Time) |
| `I wait for {long} ms` | [Then — Timing](Steps-Then-Time) |
| `I store the string of the field {string} in the context {string} for later usage` | [Then — Context](Steps-Then-Context) |
| `I ensure that the result of the query of the file {string} is equal to the CSV file {string}` | [Common — Database](Steps-Common-Database) |
| `I run the security scan for max. {int} minutes and fail on findings of risk {string} or higher` | [Security Scan](Security-Scan#sentences) |
| `I import the API definition {string} into the security scanner` | [Security Scan](Security-Scan#sentences) |
| `I run the security scan for max. {int} minutes` | [Security Scan](Security-Scan#sentences) |
| `I ensure that no security finding has a risk of {string} or higher` | [Security Scan](Security-Scan#sentences) |
| `I store the security scan reports to the directory {string}` | [Security Scan](Security-Scan#sentences) |
| `I store the security scan report to the file {string}` | [Security Scan](Security-Scan#sentences) |
| `I store the security scan report with template {string} to the file {string}` | [Security Scan](Security-Scan#sentences) |
| `I export the recorded security scan traffic to the file {string}` | [Security Scan](Security-Scan#sentences) |
| `I make sure that the security scanner is stopped` | [Security Scan](Security-Scan#sentences) |
| `I scan the dependencies for known vulnerabilities and fail on findings of severity {string} or higher` | [CVE Scan](CVE-Scan#sentences) |
| `I scan the artifacts {string} for known vulnerabilities and fail on findings of severity {string} or higher` | [CVE Scan](CVE-Scan#sentences) |
