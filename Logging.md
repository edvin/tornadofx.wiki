> [Wiki](Home) ▸ [[Documentation]] ▸ **Logging**

# Logging

`Component` has a lazy initialized instance of `java.util.Logger` named `log`. Usage:

```kotlin
log.info { "Log message here" }
```

TornadoFX makes no changes to the logging capabilities of `java.util.Logger`. See the [javadoc](https://docs.oracle.com/javase/8/docs/api/java/util/logging/Logger.html) for more information.

Next: [[Type Safe Builders]]