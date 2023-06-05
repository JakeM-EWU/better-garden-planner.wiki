---

# Camera2D.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/Camera2D.gd)

The `Camera2D.gd` script extends the `Camera2D` class in Godot. This script is responsible for managing the camera view in the game, including zooming and panning.

## Constants

- `MinZoom`: The minimum zoom level for the camera. Set to 0.1.
- `MaxZoom`: The maximum zoom level for the camera. Set to 1.5.
- `ZoomIncrement`: The amount by which the zoom level changes when the mouse wheel is scrolled. Set to 0.1.

## Variables

- `_current_zoom`: The current zoom level of the camera. Initially set to 1.0.
- `x_bounds`: The horizontal bounds for the camera movement. Initially set to 0.0.
- `y_bounds`: The vertical bounds for the camera movement. Initially set to 0.0.

## Functions

### `_ready()`

This function is called when the node enters the scene tree. It connects the `size_set` signal from the `GardenSignalBus` to the `_on_size_set` function.

### `_input(event)`

This function is called when there is an input event. It handles mouse motion and mouse button events.

- If the event is a mouse motion event and the right mouse button is pressed, it adjusts the camera position based on the mouse movement.
- If the event is a mouse button event and the button is pressed, it adjusts the zoom level based on the mouse wheel movement.

### `_on_size_set(rows: int, columns: int)`

This function is called when the `size_set` signal is emitted. It sets the `x_bounds` and `y_bounds` variables based on the number of rows and columns.

---