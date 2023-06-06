# object_library.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/object_library.gd)

The `object_library.gd` script extends the `Control` class. This script is responsible for handling the object library, including populating the library and handling object selection.

## Variables

- `object_list`: An `ItemList` node representing the object list.

## Functions

### `_ready()`

This function is called when the node enters the scene tree. It populates the library.

### `populate_library(filter: String)`

This function populates the library with objects that match the given filter.

### `_on_object_filter_text_changed(new_text)`

This function is called when the text in the object filter changes. It clears the object list and repopulates it with objects that match the new filter.

### `_on_object_list_item_selected(index)`

This function is called when an item is selected in the object list. It emits the `object_selected` signal with the name of the selected object.

### `select_first_item()`

This function selects the first item in the object list and emits the `object_selected` signal with the name of the first object.

---