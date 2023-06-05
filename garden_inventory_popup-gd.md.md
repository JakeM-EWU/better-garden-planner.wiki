# garden_inventory_popup.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/garden_inventory_popup.gd)

The `garden_inventory_popup.gd` script extends the `Window` class. This script is responsible for handling the garden inventory popup, including updating the inventory

list and handling the close request.

## Variables

- `inventory`: An array representing the inventory.
- `mynode`: A new instance of the `Label` class.
- `object_list`: A reference to the `ItemList` node named "InventoryList".

## Functions

### `_ready()`

This function is called when the node enters the scene tree. It connects the `get_placed_objects` signal to the `_on_get_placed_objects` function.

### `_on_get_placed_objects(object)`

This function is called when the `get_placed_objects` signal is emitted. It creates a tally of the objects in the inventory and calls the `populate_inventory` function with the tally.

### `populate_inventory(inventory_tally)`

This function populates the inventory list with the items in the `inventory_tally`. If the `inventory_tally` is empty, it adds a message to the list instructing the user to place objects in their garden.

### `_process(delta)`

This function is called every frame. It currently does nothing.

### `_on_close_requested()`

This function is called when a close request is received. It hides the window.

---