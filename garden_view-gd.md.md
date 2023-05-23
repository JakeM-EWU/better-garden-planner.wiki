# garden_view.gd

`garden_view.gd` is a script that extends `TileMap` and handles the rendering and interaction of the garden view.

## Enums

### `Layer`
Enumerates the different layers in the garden view:

- `GARDEN = 0`: The garden layer.
- `OBJECT = 1`: The object layer.
- `GHOST = 2`: The ghost layer.
- `UI = 3`: The UI layer.

## Properties

- `current_edit_state`: The current state of the garden editor (from the `Enums.Garden_Edit_State` enumeration).
- `_current_ui_cursor_source_id`: The source ID of the current UI cursor.
- `_current_object_key`: The key of the current object being placed.
- `_current_object_source_id`: The source ID of the current object.
- `currently_moving_object`: Whether an object is currently being moved.
- `old_location`: The previous location of the object being moved.
- `old_source_id`: The source ID of the object being moved.

## Signals

- `tile_clicked(row: int, column: int)`: Emitted when a tile in the garden is clicked.
- `tile_placed(row: int, column: int, key: String)`: Emitted when an object tile is placed in the garden at the specified row, column, and with the object's key.
- `tile_deleted(row: int, column: int)`: Emitted when an object tile is deleted from the garden at the specified row and column.
- `tile_moved(old_row: int, old_column: int, new_row: int, new_column: int)`: Emitted when an object tile is moved from the old row and column to the new row and column.

## Methods

- `_ready()`: Called when the node enters the scene tree for the first time.
- `_process(delta)`: Called every frame.
- `show_place_interface(tile)`: Shows the UI and ghost object for placing an object at the specified tile.
- `show_delete_interface(tile)`: Shows the UI for deleting an object at the specified tile.
- `show_move_interface(tile)`: Shows the UI and ghost object for moving an object from the old location to the specified tile.
- `set_edit_state(state: Enums.Garden_Edit_State)`: Sets the current edit state of the garden editor.
- `set_current_object(key: String)`: Sets the current object to be placed with the specified key.
- `show_ui_cursor(tile: Vector2i, tilemap_spritesheet_id: int, sprite_coords: Vector2)`: Shows a UI cursor at the specified tile position with the given tilemap spritesheet ID and sprite coordinates.
- `show_object_ghost(tile: Vector2i, tilemap_spritesheet_id: int, sprite_coords: Vector2)`: Shows a ghost object at the specified tile position with the given tilemap spritesheet ID and sprite coordinates.
- `tile_is_empty(tile: Vector2i) -> bool`: Returns `true` if the specified tile is empty (no object).
- `tile_is_placeable(tile: Vector2i) -> bool`: Returns `true` if the specified tile can have an object placed in it.
- `_generate_tiles(rows: int, columns: int)`: Generates the garden tiles based on the specified number of rows and columns.
- `_generate_border(rows: int, columns: int)`: Generates the border tiles around the garden.
- `_coords_to_map(row: int, column: int) -> Vector2i`: Converts row and column coordinates to a `Vector2i`.
- `_on_object_placed(row: int, column: int, object_key: String)`: Handles the signal when an object is placed in the garden.
- `_on_object_removed(row: int, column: int)`: Handles the signal when an object is removed from the garden.
