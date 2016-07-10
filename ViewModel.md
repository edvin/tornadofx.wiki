> [Wiki](Home) ▸ [[Documentation]] ▸ **ViewModel**

# ViewModel

TornadoFX doesn't force any particular architectural pattern on you as a developer, and works equally great with both [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller), [MVP](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93presenter) and their derivatives.

To help with implementing these patterns, TornadoFX provides a tool called `ViewModel` that helps you cleanly separate your ui and business logic and gives you features like *rollback*/*commit* and *dirty state checking*. These features are hard or cumbersome to implement manually so in cases where you need them we strongly encourage you to leverage the `ViewModel`.

## A typical use case

Consider a master detail view where you have a `TableView` displaying a list of people, and a `Form` where the currently selected user's information can be edited. Before we get into the ViewModel we will create a minimalistic version of this View without using the View Model.

![](http://i.imgur.com/KDWkFBy.png)

The code for our first attempt has a number of problems and we will address them one by one.

```kotlin
class PersonEditor : View() {
    override val root = BorderPane()
    var nameField : TextField by singleAssign()
    var titleField : TextField by singleAssign()
    var personTable : TableView<Person> by singleAssign()
    val persons = listOf(Person("John", "Manager"), Person("Jay", "Worker bee")).observable()

    init {
        title = "Person Editor"

        with(root) {

            center {
                // TableView showing a list of people
                tableview(persons) {
                    personTable = this
                    column("Name", Person::nameProperty)
                    column("Title", Person::titleProperty)

                    // Edit the currently selected person
                    selectionModel.selectedItemProperty().addListener { observable, oldValue, newValue ->
                        editPerson(newValue)
                    }
                }
            }

            right {
                form {
                    style { prefWidth = 300.px }

                    fieldset("Edit person") {
                        field("Name") {
                            textfield() {
                                nameField = this
                            }
                        }
                        field("Title") {
                            textfield() {
                                titleField = this
                            }
                        }
                        button("Save") {
                            setOnAction {
                                save()
                            }
                        }
                    }
                }
            }
        }
    }

    private fun editPerson(person: Person?) {
        if (person != null) {
            nameField.bind(person.nameProperty())
            titleField.bind(person.titleProperty())
        }
    }

    private fun save() {
        // Extract the selected person from the tableView
        val person = personTable.selectedItem!!

        // A real application would persist the person here
        println("Saving ${person.name} / ${person.title}")
    }

}
```

We define a View consisting of a `TableView` in the center of a BorderPane and a `Form` on the right side. We start by defining some properties for the form fields and the table itself so we can reference them later.

Then while we build the table we attach a listener to the selected item so we can call the `editPerson` function when the table selection changes. The `editPerson` function binds the properties of the selected person to the text fields in the form.

## Problems with our initial attempt

At first glance it might look OK, but when we dig deeper there are several issues.

### Manual binding

Every time the selection in the table changes, we have to rebind the data for the form fields manually. Apart from the added code and logic there is another huge problem with this: The data is updated for every change in the text fields, and the changes will even be reflected in the table. While this might look cool, it presents one big problem: What if the user doesn't want to save the changes? We have no way of rolling back, so to prevent this, we would have to skip the binding all together and manually extract the values from the text fields and create a new person object on save. In fact, this is a pattern found in many applications, even today. Implementing a "reset" button for this form would mean managing variables with the initial values and again assigning those values manually to the text fields.

### Tight coupling

When it's time to save the edited person, the save function has to extract the the selected item from the table again. For that to happen the save function has to know about the TableView. Alternatively it would have to know about the text fields like the `editPerson` function does, and manually extract the values to reconstruct a `Person` object.

## Introducing ViewModel

In the following example we have introduced ViewModel as a mediator between the `TableView` and the `Form`, but equally important it acts as a mediator between the data in the text fields and the data in the actual Person object.





 
Next: [[Type Safe CSS]]