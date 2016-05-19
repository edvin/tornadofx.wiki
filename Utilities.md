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

The `bindTo` function takes care of assigning the data to the `items` property of the TableView, as well as connecting the `comparatorProperty` of the TableView and the sorted data. You can optionally assign the `tableView.items` manually instead.

Items can be updated by calling `data.items.setAll` or `data.items.addAll` at a later time if needed.

### Filter predicate

The filter predicate controls the visible items. It accepts an item and should returns a `Boolean` to signal visibility. The list automatically refreshes when the predicate changes.

```kotlin
// Let the list show only adults
data.predicate = { it.age > 18 }
```

### Filter based on user input

The `filterWhen` function can be supplied with an observable value and a filter expression to make the predicate update whenever the observable value changes. This is very handy for filtering a list based on user input:

```kotlin
textfield {
    promptText = "Filter search"
    data.filterWhen(textProperty(), { query, item -> item.matches(query) } )
}
```

You can easily update the filter predicate based on any arbitrary mutable property by way of the `filterWhen` function.

Next: [[Error Handler]]