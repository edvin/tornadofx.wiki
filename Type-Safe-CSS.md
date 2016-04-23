> [Wiki](Home) ▸ [[Documentation]] ▸ **Type Safe CSS**

# Type-Safe CSS

TornadoFX has a type safe DSL for generating CSS, including type safe selector declarations. You can always write your stylesheets manually, but you'll find there are many advantages to using the DSL. It is discoverable, easy to refactor, and is intuitive to use. There is also support for `mixins` and the ability to generate CSS with code, even CSS based on state or configuration within your app.

### Defining a style sheet

A stylesheet is defined by implementing the `Stylesheet` interface and adding selectors in the `init` function. It's a best practice to define styles and colors in the companion object of the stylesheet and then reference these constants in the stylesheet and in the view to add classes to nodes.

```kotlin
class Styles : Stylesheet() {
    companion object {
        // Define our styles
        val wrapper by cssclass()
        val bob by cssclass()
        val alice by cssclass()
        val priceTable by cssclass()

        // Define our colors
        val dangerColor = c("#a94442")
        val hoverColor = c("#d49942")
    }

    init {
        s(wrapper) {
            padding = box(10.px)
            spacing = 10.px
        }

        s(label) {
            fontSize = 56.px
            padding = box(5.px, 10.px)
            maxWidth = infinity

            +s(bob, alice) {
                borderColor = box(dangerColor)
                borderStyle = BorderStrokeStyle(StrokeType.INSIDE, StrokeLineJoin.MITER, StrokeLineCap.BUTT, 10.0, 0.0, listOf(25.0, 5.0))
                borderWidth = box(5.px)

                +s(hover) {
                    backgroundColor = hoverColor
                }
            }
        }
    }
}
```

## Importing the stylesheet

To use a particular stylesheet, import it in the `init` block of your app class. Optionally, tell TornadoFX to reload your stylesheet whenever the app gets focus, so you can make hot changes and recompile without restarting your app.

```kotlin
class MyApp : App() {
    override val primaryView = MyView::class

    init {
        importStylesheet(Styles::class)
        reloadStylesheetsOnFocus()
    }
}
```

Note that if you use the reload function, you can add `println(this)` to the bottom of your stylesheet you output the rendered stylesheet every time it changes. You'll notice that `camelCased` selectors are converted to `camel-cased` names.

### Applying style classes to components

You can choose to use the type safe selectors shown above, or use strings, both for defining selectors and adding classes to nodes. It is a best practice to use type safe selectors everywhere, so that you can track where/if your css is defined and applied.

To add a class to a node, you first define the class in your stylesheet (see above) and then add the class to your node:

```kotlin
val list = ListView<String>()
list.addClass(Styles.priceTable)
```

The other functions `removeClass`, `hasClass`, `toggleClass` should be self explanatory.

It is also possible to manipulate classes of multiple components at once. Any List<Node> can be manipulated by `addClass`, `removeClass` and `toggleClass`. Example:

```kotlin
hbox {
    // Build a very complicated UI here

    // Apply the class 'wrapper' to all children of type HBox
    children.filter { it is HBox }.addClass(wrapper)
}
```

### Default style classes

The `Stylesheet` class defines constants for all pseudo classes and node classes used in all the default JavaFX components, to there is no need to define classes like `hover`, `label`, `button` and `listView`.

You can also define `#id` with the `cssid` delegate and ':pseudoclasses` with the `csspseudoclass` delegate.
 
### Defining colors

Colors are defined in the companion object of your stylesheet. All colors are of type `Paint` but there are convenience functions to create colors from strings eg. `c("#a94442")` or with opacity `c("green", 0.25).

### Dimensions

All measurements are type safe as well using units. (There is support for linear units (px, %, mm, pt, em, infinity, etc.), angular units (deg, rad, grad, and turn), and temporal units (s, ms)). Simply prepend the wanted unit to any number to convert it to the internal representation:

```kotlin
s(label) {
    minWidth = 100.px    
}
```

### Box

Some properties require you to supply values for `top`, `right`, `bottom` and `left` in one go. The `box` function helps you with this:

```kotlin
s(label) {
    padding = box(10.px) // all dimensions have the same value
    padding = box(10.px, 20.px) // vertical = 10, horizontal = 20
    padding = box(10.px, 20.px, 7.px, 14.px) // top, right, bottom, left with individual values
}
```

### Mixins

A mixin defines common properties that can be applied to multiple selectors. Let's imagine that you're creating a flat design for your UI, so you define a mixin and then apply it to your control selectors:

```kotlin
val flat = mixin {
    backgroundInsets = box(0.px)
    borderColor = box(Color.DARKGRAY)
}

s(button, textInput) {
    +flat
    fontWeight = FontWeight.BOLD
}

s(passwordField) {
    +flat
    backgroundColor = Color.RED
}
```

### Modifier selections (`+s`)

### Special support for SingleViewApp

For small/demo applications, you can define and apply a stylesheet directly inside the app class. Note that the automatic reload function is not compatible with inline stylesheets.

```kotlin
class CssDemo : SingleViewApp("CSS Demo") {
    override val root = VBox()

    companion object {
        val wrapper by cssclass()
        val alice by cssclass()
        val bob by cssclass()
    }

    init {
        with(root) {
            addClass(wrapper)

            label("Alice") {
                addClass(alice)
            }
            label("Bob") {
                addClass(bob)
            }
        }
        css {
            s(wrapper) {
                padding = box(10.px)
                spacing = 10.px
            }

            s(label) {
                fontSize = 56.px
                padding = box(5.px, 10.px)
                maxWidth = infinity

                +s(bob, alice) {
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

The CSS can be printed using `println(stylesheet)` and looks like this:

```css
.box {
    -fx-padding: 10px 10px 10px 10px;
    -fx-spacing: 10px;
}
.label {
    -fx-font-size: 56px;
    -fx-padding: 5px 10px 5px 10px;
    -fx-max-width: infinity;
}
.label.bob, .label.alice {
    -fx-border-color: rgba(255, 165, 0, 1) rgba(255, 165, 0, 1) rgba(255, 165, 0, 1) rgba(255, 165, 0, 1);
    -fx-border-style: segments(25.0 5.0) inside line-join miter 10.0 line-cap butt;
    -fx-border-width: 5px 5px 5px 5px;
}
```

### Selecting nodes with type safety

When you have applied your style classes to your nodes, you can use `select` and `selectAll` to retrieve the nodes based on their classes:

```kotlin
val wrapper = root.select(wrapper)
val hboxes = root.selectAll(hbox)
```

Remember that the `hbox` class is not added to HBoxes by default, so you would have to add it yourself for the above `selectAll` statement to work.

Next: [[Async Task Execution]]