> [Wiki](Home) ▸ [[Documentation]] ▸ **Resources**

# Easy access to application resources

Lot's of JavaFX API's takes resources as an `URL` or the `toExternalForm` of an URL. To retrieve a resource url one would typically write something like:

```kotlin
val myAudioClip = AudioClip(MyView::class.java.getResource("mysound.wav").toExternalForm())
```

Every `Component` has a `resources` object which can retrieve the external form url of a resource like this:

```kotlin
val myAudiClip = AudioClip(resources["mysound.wav"])
```

If you need an actual `URL` it can be retrieved like this:

```kotlin
val myResourceURL = resources.url("mysound.wav")
```

Resources are relative to the `Component` but you can also retrieve a resource by it's full path, starting with a `/`.

Next: [[Properties]]