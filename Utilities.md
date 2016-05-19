> [Wiki](Home) ▸ [[Documentation]] ▸ **Utilities**

# Utilities

## SortedFilteredList

SortedFilteredList is a wrapper for an observable list of items that can be bound to a list control like TableView, ListView etc.

The wrapper makes the data sortable and filterable.

```kotlin
// Define a list of persons
val persons = personController.listAll()

// Create a table
val table = TableView<Person>()

// Wrap the list of persons and assign the sorted filtered list to the TableView
val data = SortedFilteredList(persons).bindTo(table)
```

Items can be updated by calling `data.items.setAll` or `data.items.addAll` at a later time if needed.

### Filter predicate

The filter predicate controls what data from the original list should be shown to the user. The predicate takes an item and should returns a `boolean` to signal if the item should be visible. The list automatically refreshes when the predicate changes.

```kotlin
// Let the list show only adults
data.predicate = { it.age > 18 }

```

The `filterWhen` function can be supplied with an observable value and a filter expression to make the predicate update whenever the observable value changes. This is very handy for filtering a list based on user input:

```kotlin
textfield {
    promptText = "Filter search"
    data.filterWhen(textProperty(), { query, item -> item.matches(query) } )
}
```

Next: [[Error Handler]]