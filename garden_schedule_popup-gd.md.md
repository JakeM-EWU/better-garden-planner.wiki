# garden_schedule_popup.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/garden_schedule_popup.gd)

The `garden_schedule_popup.gd` script extends the `Window` class. This script is responsible for handling the garden schedule popup, including updating the schedule and handling the close request.

## Variables

- `schedule_tally`: A dictionary representing the schedule tally.
- `grid_container`: A reference to the `GridContainer` node named "InventoryList/GridContainer".

## Functions

### `_ready()`

This function is called when the node enters the scene tree. It connects the `get_placed_objects` signal to the `_on_get_placed_objects` function.

### `_on_get_placed_objects(object)`

This function is called when the `get_placed_objects` signal is emitted. It creates a tally of the objects in the schedule and calls the `create_schedule` function with the tally.

### `create_schedule(schedule_tally)`

This function creates a schedule from the `schedule_tally`. It adds each object to the schedule along with its planting date range, sowing location, and other details.

### `populate_schedule(schedule)`

This function populates the schedule grid with the items in the `schedule`. If the `schedule` is empty, it adds a message to the grid instructing the user to place objects in their garden.

### `_process(delta)`

This function is called every frame. It currently does nothing.

### `_on_close_requested()`

This function is called when a close request is received. It hides the window.

---