# garden_view.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/garden_view.gd)

The `garden_view.gd` script extends the `TileMap` class. This script is responsible for handling the garden view, including placing, deleting, and moving tiles.

## Variables

- `garden_height_in_pixels`: The height of the garden in pixels.
- `garden_width_in_pixels`: The width of the garden in pixels.
- `rows`: The number of rows in the garden.
- `columns`: The number of columns in the garden.
- `Layer`: An enum representing the different layers of the garden.
- `PlaceableTileSourceId`, `BorderSourceId`, `PlaceUiCursorSourceId`, `DeleteUiCursorSourceId`, `MoveUiCursorSourceId`: Constants representing the source IDs of various tiles.
- `current_edit_state`: The current state of the garden editor.
- `_current_ui_cursor_source_id`: The source ID of the current UI cursor.
- `_current_object_key`: The key of the current object.
- `_current_object_source_id`: The source ID of the current object.
- `currently_moving_object`: A boolean indicating whether an object is currently being moved.
- `old_location`: The old location of a moved object.
- `old_source_id`: The old source ID of a moved object.
- `mouse_in_menu`: A boolean indicating whether the mouse is in the menu.

## Functions

### `_ready()`

This function is called when the node enters the scene tree. It connects various signals to their corresponding functions.

### `_on_size_set(rows:int,columns:int)`

This function is called when the size of the garden is set. It generates the tiles for the new garden.

### `_on_cleared()`

This function is called when the garden is cleared. It clears all layers of the garden.

### `_process(delta)`

This function is called every frame. It clears the ghost and UI layers, and shows the appropriate interface depending on the current edit state.

### `show_place_interface(tile)`

This function shows the place interface for a given tile. If the tile is empty, it shows the UI cursor and object ghost, and emits the `tile_placed` signal if the left mouse button is pressed.

### `show_delete_interface(tile)`

This function shows the delete interface for a given tile. If the tile is not empty, it shows the UI cursor, and emits the `tile_deleted` signal if the left mouse button is pressed.

### `is_editing()`

This function returns a boolean indicating whether the garden is currently being edited.

### `show_move_interface(tile)`

This function shows the move interface for a given tile. Depending on whether an object is currently being moved, it either shows the UI cursor and starts moving the object, or shows the UI cursor and object ghost, and emits the `tile_moved` signal if the left mouse button is pressed.

### `set_edit_state(state: Enums.Garden_Edit_State)`

This function sets the current edit state and resets the `currently_moving_object` variable.

### `set_current_object(key: String)`

This function sets the current object key and source ID.

### `show_ui_cursor(tile: Vector2i, tilemap_spritesheet_id: int, sprite_coords: Vector2)`

This function shows the UI cursor at a given tile.

### `show_object_ghost(tile: Vector2i, tilemap_spritesheet_id: int, sprite_coords: Vector2)`

This function shows the object ghost at a given tile.

### `tile_is_empty(tile: Vector2i) -> bool`

This function returns a boolean indicating whether a given tile

# json_parser.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/json_parser.gd)

The `json_parser.gd` script extends the `Node` class. This script is responsible for parsing the JSON data related to the garden objects.

## Variables

- `garden_data`: A dictionary to store the garden data.

## Functions

### `_ready()`

This function is called when the node enters the scene tree. It opens the JSON file containing the garden data, parses it, and stores the data in the `garden_data` dictionary.

### `get_planting_date_range_start(object: String) -> String`

This function returns the start of the planting date range for a given object.

### `get_planting_date_range_end(object: String) -> String`

This function returns the end of the planting date range for a given object.

### `get_sowing_location(object: String) -> String`

This function returns the sowing location for a given object.

### `get_sprite_source_id(object: String) -> int`

This function returns the sprite source ID for a given object.

### `contains_dictionary(item_data: Dictionary, entry: String) -> bool`

This function checks if an item has a field, and if so, whether it contains content.

---