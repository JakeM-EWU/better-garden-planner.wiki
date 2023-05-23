# garden_creation_popup.gd

`garden_creation_popup.gd` extends `Panel` and is responsible for handling the creation of a new garden.

## Properties

- `x_slider`, `x_spin_box`, `y_slider`, `y_spin_box`, `create_button`, `project_name`: `onready` references to various UI elements on the panel.

## Signals

### `dimensions_selected(x_dimension, y_dimension)`
Emit this signal when the create button is pressed with the selected x and y dimensions.

## Methods

### `on_x_slider_change(value)`, `on_y_slider_change(value)`, `on_x_spin_box_change(value)`, `on_y_spin_box_change(value)`
These methods are called when the value of the corresponding slider or spin box changes. They update the corresponding UI element's value to match.

### `on_create_button_pressed()`
This method is called when the create button is pressed. It checks if the chosen values are valid and, if they are, emits the `dimensions_selected` signal with the selected dimensions.

### `_on_new_button_pressed()`
Makes the panel visible.

### `_on_exit_button_pressed()`
Makes the panel invisible.
