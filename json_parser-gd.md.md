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