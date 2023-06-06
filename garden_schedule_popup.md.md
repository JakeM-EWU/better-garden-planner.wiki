# Garden Schedule Popup Scene

The [Garden Schedule Popup Scene](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scenes/garden_schedule_popup.tscn) is a Godot scene that represents a popup window in the application. This popup window is used to display the garden schedule.

## Nodes

The `garden_schedule_popup` scene consists of several nodes, including:

- `gardenDetailsBackground`: This node is a `ColorRect` that provides a colored background for the popup window.

- `InventoryList`: This node is a `ScrollContainer` that contains the `GridContainer` node.

- `GridContainer`: This node is a `GridContainer` that will contain the items in the garden schedule.

The root node of the scene is `garden_schedule_popup`, which is a `Window` node. This node has the `garden_schedule_popup.gd` script attached to it. This script is responsible for managing the popup window and handling user interactions. You can find more details about this script in its [documentation page](https://github.com/jake-mcg/better-garden-planner/wiki/garden_schedule_popup-gd.md).

## Usage

The `garden_schedule_popup` scene is used to display the garden schedule in the application. It provides a user-friendly interface for viewing the items in the garden schedule.

Here is an example of how to use the `garden_schedule_popup` scene:

```gdscript
# Load the garden_schedule_popup scene
var garden_schedule_popup_scene = load("res://assets/scenes/garden_schedule_popup.tscn")

# Instance the garden_schedule_popup scene
var garden_schedule_popup = garden_schedule_popup_scene.instance()

# Add the garden_schedule_popup instance to the current scene
get_tree().get_root().add_child(garden_schedule_popup)
```

In this example, the `garden_schedule_popup` scene is loaded, instanced, and added to the current scene. The `garden_schedule_popup` scene then displays a popup window that shows the items in the garden schedule.