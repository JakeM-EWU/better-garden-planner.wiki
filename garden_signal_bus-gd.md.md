# garden_signal_bus.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/garden_signal_bus.gd)

The `garden_signal_bus.gd` script extends the `Node` class. This script is responsible for defining various signals that are used for communication between different parts of the game.

## Signals

- `object_placed(row: int, col: int, object_key: String)`: Emitted when an object is placed in the garden.
- `object_removed(row:int, col: int)`: Emitted when an object is removed from the garden.
- `size_set(rows:int, columns:int)`: Emitted when the size of the garden is set.
- `cleared()`: Emitted when the garden is cleared.
- `get_placed_objects(placed_objects: Array)`: Emitted when the placed objects in the garden are requested.
- `notebook

_updated(notebook_state:Dictionary)`: Emitted when the notebook state is updated.

---