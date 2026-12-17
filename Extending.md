# Extending the Library

Most projects only write `.feature` files. This page is for projects that add their own sentences or
change how the library sends requests.

* [Own glue on top of the REST glue](#own-glue-on-top-of-the-rest-glue)
* [Using the REST core without subclassing](#using-the-rest-core-without-subclassing)
* [Configure the HTTP client](#configure-the-http-client)
* [More extension points](#more-extension-points)

> Coming from 3.x? The constructor of the glue classes changed in 4.0.0 — see
> [Upgrading — Custom glue classes](Upgrading#custom-glue-classes-that-extend-the-rest-glue).

## Own glue on top of the REST glue

Extend `BaseRESTExecutionGlue` to write own sentences that use the request setup of the library
(path, body, headers, tokens) and store the response for the `Then` sentences:

```kotlin
class OwnRestGlue(
    jsonUtils: BddJsonUtils,
    bddProperties: BddProperties,
    restClient: BddRestClient
) : BaseRESTExecutionGlue(
    jsonUtils = jsonUtils,
    bddProperties = bddProperties,
    restClient = restClient
) {
    @When("my own glue executes a {httpMethod} call to {string}")
    fun myOwnGlueExecutesCallTo(httpMethod: HttpMethod, uri: String) {
        ScenarioStateContext.uriPath = uri
        executeRequest(httpMethod = httpMethod, authorized = false)
    }
}
```

What the base class offers (all `protected`):

| Member | Purpose |
|--------|---------|
| `executeRequest(httpMethod, authorized)` | Sends the prepared request and stores the response. |
| `executeFormDataRequest(dataTable, authorized)`, `executeUrlEncodedRequest(dataTable, authorized)` | Form requests. |
| `executePollRequestUntilResponseIsEqual(...)` | Polls — see [Poll from your own glue](Steps-When-Polling#poll-from-your-own-glue). `final`, do not declare a function with this name. |
| `exchange(httpMethod, url, headers, body)` | Sends one request and returns the response with any status. |
| `preparePath`, `targetUrlFor`, `setLatestResponse`, `handleRestError` | Open; override to change a single step. |

`restClient.client` returns the selected [REST client](Configuration-HTTP-Client#multiple-rest-clients)
(the sentence, else `default-client`). An own `targetUrlFor` that does not call the library's one gets
no service client.

Add the package of your glue to the glue path of the runner — see
[Support JUnit 5](Configuration#support-junit-5). Kotlin code in glue packages must survive
`getDeclaringClass()` — see [Upgrading](Upgrading#glue-classes-must-survive-getdeclaringclass).

## Using the REST core without subclassing

> **Added in 4.1.0.**

`com.ragin.bdd.cucumber.rest.executor.RestExecutor` sends requests (`execute`, `executeFormData`,
`executeUrlEncoded`) and polls (`poll`) without a glue base class. It stores the response in the
`ScenarioStateContext`, so the library's `Then` sentences check it.

```kotlin
class OrderSteps(
    restClient: BddRestClient,
    bddProperties: BddProperties,
    jsonUtils: BddJsonUtils,
    environment: Environment
) {
    private val executor = RestExecutor(
        restClient = restClient,
        bddProperties = bddProperties,
        jsonUtils = jsonUtils,
        environment = { environment },
        hooks = null
    )

    @When("I send the order")
    fun sendOrder() {
        executor.execute(httpMethod = HttpMethod.POST, authorized = true)
    }
}
```

- `hooks = null` gives the library behaviour. Implement `RestExecutorHooks` to change single steps.
- For the library behaviour inside a hook, call `defaultPreparePath`, `defaultTargetUrlFor`,
  `defaultHandleRestError` or `defaultExchange` of the executor. The other three hooks have no
  `default*` function: use `ScenarioStateContext.latestResponse = it` (`setLatestResponse`),
  `executor.execute(httpMethod, authorized)` (`executeRequest`) and `jsonUtils.assertJsonEquals(...)`
  (`assertJsonEquals`).
- The executor takes the hooks in its constructor, so let the hooks reach it through a `by lazy` or
  `lateinit` property.
- Unlike `BaseRESTExecutionGlue`, the executor does **not** load `cucumberTest.scenario-context` or the
  default bearer token, and it does not rebuild the client. Call `configureClient()` after a proxy change.
- An own `targetUrlFor` hook that does not call `defaultTargetUrlFor` gets no service client.

## Configure the HTTP client

> **Added in 4.1.0.** Before, the only way was to replace the whole `BddRestClient` bean.

Subclass `BddRestClient`, override a `customize` hook and register the subclass as a bean; it replaces
the library's bean. Both hooks run right before a client is built:

| Hook | Runs for |
|------|----------|
| `protected open fun customize(builder: RestClient.Builder)` | The built-in client `default` only, before the hook below. |
| `protected open fun customize(name: String, builder: RestClient.Builder)` | Every client, including `default`. |

Mutual TLS with a Spring SSL bundle:

```kotlin
@Component
class MtlsRestClient(
    bddProperties: BddProperties,
    applicationContext: ApplicationContext,
    private val sslBundles: SslBundles
) : BddRestClient(bddProperties = bddProperties, applicationContext = applicationContext) {
    override fun customize(builder: RestClient.Builder) {
        val settings = HttpClientSettings.ofSslBundle(sslBundles.getBundle("client"))
            .withRedirects(HttpRedirects.DONT_FOLLOW)
        builder.requestFactory(ClientHttpRequestFactoryBuilder.httpComponents().build(settings))
    }
}
```

Often no code is needed: a [named client with `ssl-bundle`](Configuration-HTTP-Client#multiple-rest-clients)
does mutual TLS by configuration alone.

- **A request factory set in a hook replaces the library's one.** That client then ignores the proxy
  sentence, the security scan proxy and the TLS settings (`cucumbertest.ssl.*`, `ssl-bundle`, `disable-*`).
- Only known clients are built. A client that only `customize(name, builder)` sets up still needs one
  property line, for example `cucumbertest.clients.partner.disable-check: false`.

## More extension points

| What | Where |
|------|-------|
| Own JSON-Unit matchers | [JSON-Unit — Custom Matchers](JSON-Unit#custom-matchers) |
| Report from own code | [Reporting — Reporting from your own code](Reporting#reporting-from-your-own-code) |
| Replace the security scanner | [Security Scan — Replacing the scanner](Security-Scan#replacing-the-scanner) |
| Replace the CVE scanner | [CVE Scan — Replacing the scanner](CVE-Scan#replacing-the-scanner) |
| Own `SecurityScanHooks` | [Upgrading — Custom SecurityScanHooks](Upgrading#custom-securityscanhooks) |
