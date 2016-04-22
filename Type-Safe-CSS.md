> [Wiki](Home) ▸ [[Documentation]] ▸ **Type Safe CSS**

# Type Safe CSS

TornadoFX sports it's own type safe DSL for generating CSS. Using it is optional, you can always write your stylesheets manually, but you'll find there are many advantages to using the DSL. A couple of them are discoverability and getting the syntax right the first time.

### Defining a style sheet


```kotlin

```

### Special support for SingleViewApp

For small/demo applications, you can define and apply a stylesheet directly inside the app class:

```kotlin
class CssDemo : SingleViewApp("CSS Demo") {
    override val root = VBox()

    init {
        with(root) {
            addClass("box")

            label("Alice") {
                addClass("alice")
            }
            label("Bob") {
                addClass("bob")
            }
        }
        css {
            s(".box") {
                padding = box(10.px)
                spacing = 10.px
            }

            s(".label") {
                fontSize = 56.px
                padding = box(5.px, 10.px)
                maxWidth = infinity

                +s(".bob, .alice") {
                    borderColor = box(Color.ORANGE)
                    borderStyle = BorderStrokeStyle(StrokeType.INSIDE, StrokeLineJoin.MITER, StrokeLineCap.BUTT, 10.0, 0.0, listOf(25.0, 5.0))
                    borderWidth = box(5.px)
                }
            }
        }
    }
}
```

The application will look like this:

![](http://i.imgur.com/vpUFCo9.png)

Next: [[Async Task Execution]]