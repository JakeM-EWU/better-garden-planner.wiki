# Controller.gd

`Controller.gd` is a key script that acts as the intermediary between the user interface and the garden data model. It extends `Node`, and is responsible for managing UI signals, saving and loading garden states, and creating the garden.

## Properties

- `_garden_creation_popup_scene`: A preloaded scene for creating gardens.
- `_ui`: An `onready` reference to the `UI` node.
- `_garden_data`: An `onready` reference to the `Garden` node.

## Methods

### `_ready()`
This method is called when the node is added to the scene. It connects UI signals and creates a default garden of size 100x100. It also checks and creates a save folder if one doesn't exist.

### `connect_ui_signals()`
Connects UI signals to appropriate handler methods.

### `_on_object_place_requested(row:int,column:int,object_key:String)`
Handler for `object_place_requested` signal. It instructs the garden data model to place an object.

### `_on_object_remove_requested(row:int, column:int)`
Handler for `object_remove_requested` signal. It instructs the garden data model to remove an object.

### `_on_object_move_requested(old_row: int, old_column: int, row: int, column: int)`
Handler for `object_move_requested` signal. It instructs the garden data model to move an object.

### `_on_load_requested()`
Handler for `load_file_requested` signal. Prompts the user to select a file and then attempts to load the garden from it.

### `_on_save_requested()`
Handler for `save_file_requested` signal. Prompts the user to select a file and then attempts to save the current garden state to it.

### `_on_exit_program_requested()`
Handler for `exit_program_requested` signal. This method closes the application.

### `create_garden(rows:int, columns:int)`
Creates a new garden grid with the given number of rows and columns.

### `create_and_load_garden(file:FileAccess)`
Loads a garden state from the given file.

### `save_garden(file:FileAccess)`
Attempts to save the current garden state to the given file.

### `open_file_and_load(path:String)`
Opens a file at the given path for reading and loads a garden state from it.

### `open_file_and_save(path:String)`
Opens a file at the given path for writing and saves the current garden state to it.
