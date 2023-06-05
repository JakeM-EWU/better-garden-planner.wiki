---

# Garden.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/Garden.gd)

The `Garden.gd` script defines a class named `Garden` that extends the `Node` class. This script is responsible for managing the garden data in the game, including the placement and removal of objects.

## Variables

- `rows`: The number of rows in the garden.
- `columns`: The number of columns in the garden.
- `placed_objects`: A 2D array representing the objects placed in the garden.

## Functions

### `create_garden(rows: int, columns: int) -> void`

This function creates a new garden with the specified number of rows and columns. It emits the `cleared` and `size_set` signals and initializes the `placed_objects` array.

### `place_object(row: int, column: int, object_key: String)`

This function places an object at the specified row and column in the garden. It updates the `placed_objects` array and emits the `object_placed` signal.

### `remove_object(row: int, column: int)`

This function removes an object from the specified row and column in the garden. It updates the `placed_objects` array and emits the `object_removed` signal.

### `move_object(old_row: int, old_column: int, row: int, column: int)`

This function moves an object from one location to another in the garden. It uses the `remove_object` and `place_object` functions to update the `placed_objects` array.

### `save_to_file(file:FileAccess)`

This function saves the garden data to a file. The file must already be open for writing. It saves the number of rows, columns, and the `placed_objects` array.

### `load_from_file(file:FileAccess)`

This function loads garden data from a file. The file must already be open for reading. It loads the number of rows, columns, and the `placed_objects` array, and emits the `cleared` and `size_set` signals.

### `show_garden_details(placed_objects)`

This function emits the `show_garden_details` signal with the `placed_objects` array as a parameter.

### `get_placed_objects()`

This function emits the `get_placed_objects` signal with the `placed_objects` array as a parameter.

---