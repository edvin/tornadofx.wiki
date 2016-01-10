> [Wiki](Home) ▸ [[Documentation]] ▸ **REST Client**

# REST Client

Tornado FX comes with a REST Client built on top of Apache HttpClient 4. The actual HttpClient is not hidden from you, so you can use all the bells and whistles you are used to, but Tornado FX adds functionality spesific to REST communication in the form of extension functions.

_If you don't use the REST Client in your application, feel free to exclude the `httpclient` and `javax.json` dependencies from your project descriptor._

## Configuration

If you mostly access the same api on every call, you can set a base uri so subsequent calls only need to include relative urls. You can configure the base url anywhere you like, but the `init` function of your `App` class is a good place to do it.

```kotlin
class MyApp : App() {
    override val primaryView = MyView::class

    init {
        val api = find(Rest::class)
        api.baseURI = "http://contoso.com/api"
    }
}
```

Inject the `Rest` controller into your controllers in the [normal way](Dependency Injection).

## Basic operations

There are convenience functions to perform `GET`, `PUT`, `POST` and `DELETE` operations. These functions, with the exception of `GET`, takes an optional parameter with either a `JSON` object or a `JsonModel` object.

```kotlin

```

## Authentication

## Intercept failed calls

## Progress indicator

Next: [[Error Handler]]