# garden_signal_bus.gd

`garden_signal_bus.gd` extends `Node` and serves as a signal bus for garden-related events.

## Signals

- `object_placed(row: int, col: int, object_key: String)`: Emitted when an object is placed in the garden at the specified row, column, and with the object's key.
- `object_removed(row: int, col: int)`: Emitted when an object is removed from the garden at the specified row and column.
- `size_set(rows: int, columns: int)`: Emitted when the size of the garden is set to the specified number of rows and columns.
- `cleared()`: Emitted when the garden is cleared.

## Methods

No methods are defined in this script.
