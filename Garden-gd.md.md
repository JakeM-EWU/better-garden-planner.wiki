# Garden.gd

`Garden.gd` is a core script that handles the logic and data representation of the garden. It extends `Node`, and primarily functions to manage the placement of objects in the garden grid, as well as saving and loading garden states.

## Properties

- `rows`: An integer representing the number of rows in the garden grid.
- `columns`: An integer representing the number of columns in the garden grid.
- `placed_objects`: A 2D array storing the garden objects placed in the grid. Each element is identified by a string key.

## Methods

### `create_garden(rows: int, columns: int) -> void`
Creates a new garden grid with the given number of rows and columns. This also emits a `size_set` signal and initializes the `placed_objects` array.

### `place_object(row: int, column: int, object_key: String)`
Places an object with the given key at the specified location in the garden grid. This also emits an `object_placed` signal.

### `remove_object(row: int, column: int)`
Removes the object at the specified location in the garden grid. This also emits an `object_removed` signal.

### `move_object(old_row: int, old_column: int, row: int, column: int)`
Moves an object from one location to another in the garden grid.

### `save_to_file(file: FileAccess)`
Saves the current state of the garden to a file. The file must already be open for writing. This method currently only saves the garden plan, but it can be extended to save other parts of a project.

### `load_from_file(file: FileAccess)`
Loads a garden state from a file. The file must already be open for reading. This method currently only loads the garden plan, but it can be extended to load other parts of a project.
