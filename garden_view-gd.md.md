# GardenView Class

The `GardenView` class extends the `TileMap` class in Godot. It is responsible for managing the visual representation of the garden in the application. This includes handling user interactions with the garden such as placing, deleting, and moving objects.

## Properties

- `garden_height_in_pixels`: The height of the garden in pixels. It is calculated as the number of rows multiplied by the size of each cell quadrant.

- `garden_width_in_pixels`: The width of the garden in pixels. It is calculated as the number of columns multiplied by the size of each cell quadrant.

- `rows`: The number of rows in the garden.

- `columns`: The number of columns in the garden.

- `Layer`: An enumeration representing the different layers of the garden. These include the garden layer, object layer, ghost layer, and UI layer.

- `PlaceableTileSourceId`, `BorderSourceId`, `PlaceUiCursorSourceId`, `DeleteUiCursorSourceId`, `MoveUiCursorSourceId`: Constants representing the source IDs of various elements in the garden.

- `current_edit_state`: The current state of the garden editor. It can be in one of the following states: NONE, PLACE, DELETE, or MOVE.

- `_current_ui_cursor_source_id`: The source ID of the current UI cursor.

- `_current_object_key`: The key of the current object being placed, deleted, or moved.

- `_current_object_source_id`: The source ID of the current object being placed, deleted, or moved.

- `currently_moving_object`: A boolean indicating whether an object is currently being moved.

- `old_location`: The previous location of an object being moved.

- `old_source_id`: The source ID of the object being moved.

- `mouse_in_menu`: A boolean indicating whether the mouse is currently in the menu.

## Signals

- `tile_clicked(row: int, column: int)`: Emitted when a tile in the garden is clicked.

- `tile_placed(row: int, column: int, key: String)`: Emitted when a tile is placed in the garden.

- `tile_deleted(row: int, column: int)`: Emitted when a tile is deleted from the garden.

- `tile_moved(old_row: int, old_column: int, new_row: int, new_column: int)`: Emitted when a tile is moved within the garden.

## Methods

- `_ready()`: Called when the node enters the scene tree for the first time. It connects various signals to their corresponding methods.

- `_on_size_set(rows:int,columns:int)`: Called when the size of the garden is set. It generates the tiles for the new garden.

- `_on_cleared()`: Called when the garden is cleared. It clears all layers of the garden.

- `_process(delta)`: Called every frame. It clears the ghost and UI layers, and handles user interactions based on the current edit state.

- `show_place_interface(tile)`: Shows the interface for placing an object at the specified tile.

- `show_delete_interface(tile)`: Shows the interface for deleting an object at the specified tile.

- `is_editing()`: Returns true if the garden is currently in an editing state (PLACE, DELETE, or MOVE).

- `show_move_interface(tile)`: Shows the interface for moving an object to the specified tile.

- `set_edit_state(state: Enums.Garden_Edit_State)`: Sets the current edit state of the garden.

- `set_current_object(key: String)`: Sets the current object key and source ID based on the provided key.

- `show_ui_cursor(tile: Vector2i, tilemap_spritesheet_id: int, sprite_coords: Vector

2)`: Shows the UI cursor at the specified tile.

- `show_object_ghost(tile: Vector2i, tilemap_spritesheet_id: int, sprite_coords: Vector2)`: Shows a ghost of the object at the specified tile.

- `tile_is_empty(tile: Vector2i) -> bool`: Returns true if the specified tile is empty.

- `tile_is_placeable(tile: Vector2i) -> bool`: Returns true if an object can be placed at the specified tile.

- `_generate_tiles(rows: int, columns: int)`: Generates the tiles for the garden based on the specified number of rows and columns.

- `center_garden()`: Centers the garden in the scene.

- `_generate_border(rows: int, columns: int)`: Generates the border for the garden based on the specified number of rows and columns.

- `_coords_to_map(row: int, column: int) -> Vector2i`: Converts the specified row and column to a Vector2i.

- `_on_object_placed(row: int, column: int, object_key: String)`: Called when an object is placed in the garden. It sets the cell at the specified location to the object.

- `_on_object_removed(row: int, column: int)`: Called when an object is removed from the garden. It clears the cell at the specified location.

- `_on_menu_mouse_entered()`: Called when the mouse enters the menu. It sets `mouse_in_menu` to true.

- `_on_menu_mouse_exited()`: Called when the mouse exits the menu. It sets `mouse_in_menu` to false.