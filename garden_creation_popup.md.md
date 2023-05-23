## Garden Creation Popup

This scene represents a popup window for creating a new garden. It provides options for specifying the garden name and dimensions.

### Properties

- **GardenCreationPopup** (Panel): The root panel node of the popup window.
  - **CreateButton** (Button): A button for creating the garden.
  - **ExitButton** (Button): A button for closing the popup window.
  - **VBoxContainer** (VBoxContainer): A vertical box container for organizing the content of the popup window.
    - **Title** (Label): A label displaying the title of the popup window.
    - **GardenNameLabel** (Label): A label for the garden name input field.
    - **GardenName** (LineEdit): A text input field for entering the garden name.
    - **DimensionsLabel** (Label): A label for the garden dimensions input fields.
    - **DimensionsContainer** (HBoxContainer): A horizontal box container for organizing the garden dimensions input fields.
      - **XDimensionSlider** (HSlider): A slider for specifying the X dimension of the garden.
      - **XDimensionSpinBox** (SpinBox): A spin box for specifying the X dimension of the garden.
    - **YDimensionsContainer** (HBoxContainer): A horizontal box container for organizing the garden dimensions input fields.
      - **YDimensionSlider** (HSlider): A slider for specifying the Y dimension of the garden.
      - **YDimensionSpinBox** (SpinBox): A spin box for specifying the Y dimension of the garden.

### Signals

- **pressed**: This signal is emitted when the "Create" button is pressed.
- **value_changed**: This signal is emitted when the value of any of the garden dimension input fields is changed.

### Methods

- **on_create_button_pressed**: This method is called when the "Create" button is pressed. It triggers the creation of the garden based on the specified parameters.
- **_on_exit_button_pressed**: This method is called when the "Exit" button is pressed. It closes the popup window.
- **on_x_slider_change**: This method is called when the value of the X dimension slider is changed. It updates the corresponding spin box value.
- **on_x_spin_box_change**: This method is called when the value of the X dimension spin box is changed. It updates the corresponding slider value.
- **on_y_slider_change**: This method is called when the value of the Y dimension slider is changed. It updates the corresponding spin box value.
- **on_y_spin_box_change**: This method is called when the value of the Y dimension spin box is changed. It updates the corresponding slider value.

