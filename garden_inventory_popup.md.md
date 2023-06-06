# Garden Inventory Popup Scene

The [Garden Inventory Popup Scene](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scenes/garden_inventory_popup.tscn) is a Godot scene that represents a popup window in the application. This popup window is used to display the inventory of the garden.

## Nodes

The `garden_inventory_popup` scene consists of several nodes, including:

- `ColorRect`: This node is a `ColorRect` that provides a colored background for the popup window.

- `InventoryList`: This node is an `ItemList` that displays the items in the garden inventory.

The root node of the scene is `garden_inventory_popup`, which is a `Window` node. This node has the `garden_inventory_popup.gd` script attached to it. This script is responsible for managing the popup window and handling user interactions. You can find more details about this script in its [documentation page](https://github.com/jake-mcg/better-garden-planner/wiki/garden_inventory_popup-gd.md).

## Usage

The `garden_inventory_popup` scene is used to display the inventory of the garden in the application. It provides a user-friendly interface for viewing the items in the garden.

Here is an example of how to use the `garden_inventory_popup` scene:

```gdscript
# Load the garden_inventory_popup scene
var garden_inventory_popup_scene = load("res://assets/scenes/garden_inventory_popup.tscn")

# Instance the garden_inventory_popup scene
var garden_inventory_popup = garden_inventory_popup_scene.instance()

# Add the garden_inventory_popup instance to the current scene
get_tree().get_root().add_child(garden_inventory_popup)
```

In this example, the `garden_inventory_popup` scene is loaded, instanced, and added to the current scene. The `garden_inventory_popup` scene then displays a popup window that shows the items in the garden inventory.