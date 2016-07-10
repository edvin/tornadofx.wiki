> [Wiki](Home) ▸ [[Documentation]] ▸ **ViewModel**

# ViewModel

TornadoFX doesn't force any particular architectural pattern on you as a developer, and works equally great with both [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller), [MVP](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93presenter) and their derivatives.

To help with implementing these patterns, TornadoFX provides a helper called `ViewModel` that helps you clean up your UI logic considerably, and also gives you features like *rollback*/*commit* and *dirty state checking*. These features are hard or cumbersome to implement manually so in cases where you need them we strongly encourage you to leverage the `ViewModel`.


 
Next: [[Type Safe CSS]]