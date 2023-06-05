---

# controller.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/controller.gd)

The `controller.gd` script defines a class named `Controller` that extends the `Node` class. This script is responsible for managing the main game logic, including user interactions and file operations.

## Constants

- `UserProjectsDirectory`: The directory where user projects are saved. Set to "user://projects".

## Variables

- `_garden_creation_popup_scene`: A preloaded scene for the garden creation popup.
- `_ui`: A reference to the `Ui` node.
- `_garden_data`: A reference to the `Garden` node.

## Functions

### `_ready()`

This function is called when the node enters the scene tree. It calls the `connect_ui_signals` function to connect UI signals.

### `connect_ui_signals()`

This function connects various signals from the `_ui` node to functions in the `Controller` class.

### `_on_placed_objects_requested()`

This function calls the `get_placed_objects` function of the `_garden

_data` node when the `placed_objects_requested` signal is emitted.

### `_on_object_place_requested(row:int,column:int,object_key:String)`

This function calls the `place_object` function of the `_garden_data` node when the `object_place_requested` signal is emitted.

### `_on_object_remove_requested(row:int, column:int)`

This function calls the `remove_object` function of the `_garden_data` node when the `object_remove_requested` signal is emitted.

### `_on_create_garden_requested(rows,columns)`

This function calls the `create_garden` function when the `create_garden_requested` signal is emitted.

### `_on_object_move_requested(old_row: int, old_column: int, row: int, column: int)`

This function calls the `move_object` function of the `_garden_data` node when the `object_move_requested` signal is emitted.

### `_on_load_requested()`

This function prompts the user to select a file to load when the `load_file_requested` signal is emitted. It then calls the `open_file_and_load` function with the selected path.

### `_on_save_requested()`

This function prompts the user to select a file to save when the `save_file_requested` signal is emitted. It then calls the `open_file_and_save` function with the selected path.

### `_on_exit_program_requested()`

This function quits the program when the `exit_program_requested` signal is emitted.

### `_on_export_image_requested()`

This function exports an image of the current viewport when the `export_image_requested` signal is emitted.

### `create_garden(rows:int, columns:int)`

This function calls the `create_garden` function of the `_garden_data` node to create a new garden.

### `create_and_load_garden(file:FileAccess)`

This function calls the `load_from_file` function of the `_garden_data` node to load a garden from a file.

### `save_garden(file:FileAccess)`

This function calls the `save_to_file` function of the `_garden_data` node to save the garden to a file.

### `open_file_and_load(path:String)`

This function opens a file at the specified path and calls the `create_and_load_garden` function to load a garden from the file.

### `open_file_and_save(path:String)`

This function opens a file at the specified path and calls the `save_garden` function to save the garden to the file.

### `_on_notebook_update_requested(new_notebook_state:Dictionary)`

This function calls the `update_notebook_data` function of the `NotebookData` node when the `notebook_update_requested` signal is emitted.

---