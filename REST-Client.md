> [Wiki](Home) ▸ [[Documentation]] ▸ **REST Client**

# REST Client

Tornado FX comes with a REST Client built on top of Apache HttpClient 4. The actual HttpClient is not hidden from you, so you can use all the bells and whistles you are used to, but Tornado FX adds functionality spesific to REST communication in the form of extension functions.

_If you don't use the REST Client in your application, feel free to exclude the `httpclient` and `javax.json` dependencies from your project descriptor._

## Configuration

If you mostly access the same api on every call, you can set a base uri so subsequent calls only need to include relative urls. You can configure the base url anywhere you like, but the `init` function of your `App` class is a good place to do it.

```kotlin
class MyApp : App() {
    init {
        val api = find(Rest::class)
        api.baseURI = "http://contoso.com/api"
    }
}
```

Inject the `Rest` controller into your controllers in the [normal way](Dependency Injection).

## Basic operations

There are convenience functions to perform `GET`, `PUT`, `POST` and `DELETE` operations.

```kotlin
class CustomerController : Controller() {
    val api = Rest by inject()

    fun loadCustomers(): ObservableList<Customer> = 
        api.get("customers").list().toModel()
}
```
> CustomerController with loadCustomers call

So, what exactly is going on in the `loadCustomers` function? First we call `api.get("customers")` which will perform the call and return a `HttpResponse` object from the Apache HttpClient. We then call the extension function `HttpResponse.list()` which will consume the response and convert it to a `javax.json.JsonArray`. Lastly, we call the extension function `JsonArray.toModel()` which creates one `Customer` object per `JsonObject` in the array and calls `JsonModel.updateModel` on it. In this example, the type argument is taken from the function return type, but you could also write the above method like this if you prefer:

```kotlin
fun loadCustomers() = api.get("customers").list().toModel(Customer::class)
```

How you provide the type argument to the `toModel` function is a matter of taste, so choose the syntax you are most comfortable with.

With the exception of `GET`, these functions take an optional parameter with either a `JSON` object or a `JsonModel` object that will form the payload of your request.

The following example updates a customer object.

```kotlin
fun updateCustomer(customer: Customer) = api.put("customers/${customer.id}", customer)
```

If the api endpoint returns the customer object to us after save, we would simply append a `toModel` call at the end of the function.

```kotlin
fun updateCustomer(customer: Customer) = api.put("customers/${customer.id}", customer)
    .toModel(Customer::class)
```

## Error handling

## Authentication

## Intercept failed calls

## Progress indicator

Next: [[Error Handler]]