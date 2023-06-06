# Ui Class

The `Ui` class extends the `Node` class in Godot. It is responsible for managing the user interface (UI) of the application. This includes handling user interactions with the menu and emitting signals based on these interactions.

## Properties

- `_garden_view`: A `GardenView` object that represents the garden view in the UI.
- `_object_library`: An `ObjectLibrary` object that represents the object library in the UI.
- `_action_state_label`: A `Label` object that represents the action state label in the UI.
- `_garden_inventory_popup`: A `Popup` object that represents the garden inventory popup in the UI.
- `_garden_schedule_popup`: A `Popup` object that represents the garden schedule popup in the UI.

## Signals

- `object_place_requested(row: int, column, object_key: String)`: Emitted when the user requests to place an object in the garden.
- `object_remove_requested(row: int, column: int)`: Emitted when the user requests to remove an object from the garden.
- `object_move_requested(old_row: int, old_column: int, new_row: int, new_column: int)`: Emitted when the user requests to move an object in the garden.
- `object_select_requested(row: int,column: int)`: Emitted when the user requests to select an object in the garden.
- `load_file_requested()`: Emitted when the user requests to load a file.
- `save_file_requested()`: Emitted when the user requests to save a file.
- `export_image_requested()`: Emitted when the user requests to export an image.
- `exit_program_requested()`: Emitted when the user requests to exit the program.
- `get_placed_objects_requested()`: Emitted when the user requests to get the placed objects in the garden.
- `notebook_update_requested(new_notebook_state:Dictionary)`: Emitted when the user requests to update the notebook. Emits a dictionary representing the new state of the notebook.
- `create_garden_requested(rows:int, columns:int)`: Emitted when the user requests to create a new garden.

## Methods

- `_on_notebook_scene_notebook_update_requested(new_notebook_state:Dictionary)`: Emitted when the notebook scene requests to update the notebook. Emits a dictionary representing the new state of the notebook.
- `_on_file_id_pressed(id)`: Connected to the file menu's `PopupMenu.index_pressed` signal. Handles the user's interaction with the file menu.
- `prompt_create_garden()`: Prompts the user to create a garden with a dialog box.
- `prompt_load_file()->String`: Prompts the user to load a file and returns the selected file path as a string.
- `prompt_save_file()->String`: Prompts the user to save a file and returns the selected file path as a string.
- `_on_object_library_object_selected(object_name: String)`: Handles the user's selection of an object in the object library.
- `_on_edit_id_pressed(id)`: Connected to the edit menu's `PopupMenu.index_pressed` signal. Handles the user's interaction with the edit menu.
- `set_menu_visibility(is_visible: bool)`: Sets the visibility of the menu.
- `show_image_message(filepath: String)`: Shows a message in the action state label that an image has been saved at the specified file path.
- `_reset_view()`: Resets the view of the UI.
- `_on_garden_view_tile_deleted(row, column)`: Emitted when a tile is deleted in the garden view.
- `_on_garden_view_tile_moved(old_row, old_column, new_row, new_column)`: Emitted when a

tile is moved in the garden view.
- `_on_garden_view_tile_placed(row, column, key)`: Emitted when a tile is placed in the garden view.
- `_on_view_id_pressed(id)`: Connected to the view menu's `PopupMenu.index_pressed` signal. Handles the user's interaction with the view menu.
- `_on_help_id_pressed(id)`: Connected to the help menu's `PopupMenu.index_pressed` signal. Handles the user's interaction with the help menu.

## Enums

- `File_Menu_Option`: Enum for the options in the file menu.
- `Edit_Menu_Option`: Enum for the options in the edit menu.
- `View_Menu_Option`: Enum for the options in the view menu.