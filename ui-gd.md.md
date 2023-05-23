# ui.gd

`ui.gd` extends `Node` and handles the user interface functionality.

## Enums

### `File_Menu_Option`

- `EXIT = 1`: Exit option in the file menu.
- `CREATE_GARDEN = 2`: Create garden option in the file menu.
- `SAVE_AS = 3`: Save as option in the file menu.
- `LOAD = 4`: Load option in the file menu.

### `Edit_Menu_Option`

- `PLACE = 0`: Place option in the edit menu.
- `DELETE = 1`: Delete option in the edit menu.
- `MOVE = 2`: Move option in the edit menu.

## Properties

- `_garden_view`: Reference to the `GardenView` node.
- `_object_library`: Reference to the `ObjectLibrary` node.
- `_action_state_label`: Reference to the `Label` node for displaying the action state.

## Signals

- `object_place_requested(row: int, column: int, object_key: String)`: Emitted when an object placement is requested at the specified row, column, and with the object key.
- `object_remove_requested(row: int, column: int)`: Emitted when an object removal is requested at the specified row and column.
- `object_move_requested(old_row: int, old_column: int, new_row: int, new_column: int)`: Emitted when an object movement is requested from the old row and column to the new row and column.
- `object_select_requested(row: int, column: int)`: Emitted when an object selection is requested at the specified row and column.
- `load_file_requested()`: Emitted when a file load is requested.
- `save_file_requested()`: Emitted when a file save is requested.
- `exit_program_requested()`: Emitted when a program exit is requested.

## Constants

- `SaveFileDialogScene`: Preloaded scene for the save file dialog.
- `LoadFileDialogScene`: Preloaded scene for the load file dialog.

## Methods

- `_process(delta)`: Called every frame.
- `_on_file_id_pressed(id)`: Handles the signal when a file menu option is pressed.
- `prompt_load_file() -> String`: Displays the load file dialog and returns the selected file path.
- `prompt_save_file() -> String`: Displays the save file dialog and returns the selected file path.
- `_on_object_library_object_selected(object_name: String)`: Handles the signal when an object is selected from the object library.
- `_on_edit_id_pressed(id)`: Handles the signal when an edit menu option is pressed.
- `_reset_view()`: Resets the UI view to the default state.
- `_on_garden_view_tile_deleted(row, column)`: Handles the signal when a tile is deleted in the garden view.
- `_on_garden_view_tile_moved(old_row, old_column, new_row, new_column)`: Handles the signal when a tile is moved in the garden view.
- `_on_garden_view_tile_placed(row, column, key)`: Handles the signal when a tile is placed in the garden view.
