# json_parser.gd

`json_parser.gd` extends `Node` and is responsible for parsing JSON data and retrieving information about garden objects.

## Properties

- `garden_data`: A dictionary containing the parsed JSON data.

## Methods

- `_ready()`: Called when the node enters the scene tree for the first time. Parses the JSON data from the file "res://assets/data/plant_data.json" into the `garden_data` dictionary.
- `get_start_seeds_indoors(object: String) -> Dictionary`: Returns a dictionary containing the indoor planting dates for frost and moon for the specified object key. Returns an empty dictionary if not available.
- `get_plant_seedlings_or_transplants_data(object: String) -> Dictionary`: Returns a dictionary containing the plant seedlings or transplants dates for frost and moon for the specified object key. Returns an empty dictionary if not available.
- `get_start_seeds_outdoors_data(object: String) -> Dictionary`: Returns a dictionary containing the outdoor planting dates for frost and moon for the specified object key. Returns an empty dictionary if not available.
- `get_sprite_source_id(object: String) -> int`: Returns the sprite source ID for the specified object key. Returns -1 if not available.
- `contains_dictionary(item_data: Dictionary, entry: String) -> bool`: Checks if an item in the `item_data` dictionary has the specified `entry` field and if it contains a dictionary.
