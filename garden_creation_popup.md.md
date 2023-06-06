# Garden Creation Popup Scene

The [Garden Creation Popup Scene](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scenes/garden_creation_popup.tscn) is a Godot scene that represents a popup window in the application. This popup window is used to create a new garden by specifying its dimensions.

## Nodes

The `GardenCreationPopup` scene consists of several nodes, including:

- `VBoxContainer`: This node is a container that arranges its children vertically. It contains several child nodes, including `Title`, `DimensionsLabel`, `DimensionsContainer`, and `YDimensionsContainer`.

- `Title`: This node is a `Label` that displays the title of the popup window.

- `DimensionsLabel`: This node is a `Label` that displays the text "Dimensions (X, Y):".

- `DimensionsContainer` and `YDimensionsContainer`: These nodes are `HBoxContainer` nodes that contain `HSlider` and `SpinBox` nodes for specifying the X and Y dimensions of the new garden, respectively.

- `CreateButton`: This node is a `Button` that, when pressed, triggers the creation of a new garden with the specified dimensions.

- `ExitButton`: This node is a `Button` that, when pressed, closes the popup window.

The root node of the scene is `GardenCreationPopup`, which has the `garden_creation_popup.gd` script attached to it. This script is responsible for managing the popup window and handling user interactions. You can find more details about this script in its [documentation page](https://github.com/jake-mcg/better-garden-planner/wiki/garden_creation_popup-gd.md).

## Usage

The `GardenCreationPopup` scene is used to create a new garden in the application. It provides a user-friendly interface for specifying the dimensions of the new garden.

Here is an example of how to use the `GardenCreationPopup` scene:

```gdscript
# Load the GardenCreationPopup scene
var garden_creation_popup_scene = load("res://assets/scenes/garden_creation_popup.tscn")

# Instance the GardenCreationPopup scene
var garden_creation_popup = garden_creation_popup_scene.instance()

# Add the GardenCreationPopup instance to the current scene
get_tree().get_root().add_child(garden_creation_popup)
```

In this example, the `GardenCreationPopup` scene is loaded, instanced, and added to the current scene. The `GardenCreationPopup` scene then displays a popup window that allows the user to specify the dimensions of the new garden.