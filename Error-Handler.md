> [Wiki](Home) ▸ [[Documentation]] ▸ **Error Handler**

# Error Handler

By default, Tornado FX installs a custom `UncaughtExceptionHandler` called [DefaultErrorHandler](https://github.com/edvin/tornadofx/blob/master/src/main/kotlin/tornadofx/ErrorHandler.kt).

If an error is thrown, this error handler will pop up a dialog describing the error along with a stack trace. To configure a custom error handler, implement `Thread.UncaughtExceptionHandler` and install it:

```kotlin
class MyApp : App() {

    init {
        Thread.setDefaultUncaughtExceptionHandler(MyCustomErrorHandler())
    }
}
``` 

[[https://github.com/edvin/tornadofx/blob/master/src/docs/img/errorhandler.png|alt=Default Error Handler]]

Next: Create your first Tornado FX application. [Report any issues](https://github.com/edvin/tornadofx/issues). Have fun!