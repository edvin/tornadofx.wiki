> [Wiki](Home) ▸ [[Documentation]] ▸ **ViewModel**

# ViewModel

TornadoFX doesn't force any particular architectural pattern on you as a developer, and works equally great with both [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller), [MVP](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93presenter) and their derivatives.

To help with implementing these patterns, TornadoFX provides a tool called `ViewModel` that helps you cleanly separate your ui and business logic and gives you features like *rollback*/*commit* and *dirty state checking*. These features are hard or cumbersome to implement manually so in cases where you need them we strongly encourage you to leverage the `ViewModel`.

## A typical use case

Consider a master detail view where you have a `TableView` displaying a list of people, and a `Form` where the currently selected user's information can be edited. Before we get into the ViewModel we will create a minimalistic version of this View without it.




 
Next: [[Type Safe CSS]]