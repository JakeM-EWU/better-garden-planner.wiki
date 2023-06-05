# garden_creation_popup.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/garden_creation_popup.gd)

The `garden_creation_popup.gd` script defines a class named `GardenCreationPanel` that extends the `Panel` class. This script is responsible for handling the garden creation popup, including updating sliders and spin boxes, and handling button presses.

## Variables

- `x_slider`: A reference to the X dimension slider.
- `x_spin_box`: A reference to the X dimension spin box.
- `y_slider`: A reference to the Y dimension slider.
- `y_spin_box`: A reference to the Y dimension spin box.
- `create_button`: A reference to the create button.

## Functions

### `on_x_slider_change(value)`, `on_y_slider_change(value)`, `on_x_spin_box_change(value)`, `on_y_spin_box_change(value)`

These functions are called when the value of the respective slider or spin box changes. They update the value of the corresponding spin box or slider to match the new value.

### `on_create_button_pressed()`

This function is called when the create button is pressed. It checks if the selected dimensions are valid and emits the `dimensions_selected_or_cancelled` signal with the selected dimensions.

### `_on_new_button_pressed()`

This function is called when the new button is pressed. It makes the panel visible.

### `_on_exit_button_pressed()`

This function is called when the exit button is pressed. It emits the `dimensions_selected_or_cancelled` signal with -1, -1 and makes the panel invisible.

---