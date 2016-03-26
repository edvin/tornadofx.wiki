> [Wiki](Home) ▸ [[Documentation]] ▸ **Dependency Injection**

# Dependency Injection

`View` and `Controller` are singletons, so you need some way to access the instance of a specific component. Tornado FX supports dependency injection, but you can also lookup components with the `find` function.

```kotlin
val myController = find(MyController::class)
```

When you call `find`, the component corresponding to the given class is looked up in a global component registry. If it did not exist prior to the call, it will be created and inserted into the registry before the function returns.

If you want to declare the controller referance as a field member however, you should use the `inject` delegate instead. This is a lazy mechanism, so the actual instance will only be created the first time you call a function on the injected resource. Using `inject` is always prefered, as it allows your components to have circular dependencies.

```kotlin
val myController: MyController by inject()
```

Next: [[Config]]