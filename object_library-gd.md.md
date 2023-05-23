# object_library.gd

`object_library.gd` extends `Control` and handles the functionality of the object library.

## Signals

- `object_selected(object_name)`: Emitted when an object is selected from the library.

## Properties

- `object_list`: An `ItemList` control representing the object list.

## Methods

- `_ready()`: Called when the node enters the scene tree for the first time. Populates the object library with objects.
- `populate_library(filter: String)`: Populates the object library based on the specified filter.
- `_on_object_filter_text_changed(new_text)`: Handles the signal when the object filter text is changed.
- `_on_object_list_item_selected(index)`: Handles the signal when an item in the object list is selected.
- `select_first_item()`: Selects the first item in the object list.
