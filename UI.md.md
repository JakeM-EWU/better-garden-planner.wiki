# UI Scene

The [UI Scene](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scenes/UI.tscn) is a Godot scene that represents the user interface of the application. It contains various nodes that manage the display and interaction of the UI components.

## Nodes

The `UI` scene consists of several nodes, including:

- `CanvasLayer`: This node is used to display UI elements that should always be visible on the screen, regardless of the camera's position in the 2D world. It contains several child nodes, including `Menu`, `NotebookScene`, `garden_inventory_popup`, `garden_schedule_popup`, and `Object Library`.

- `Garden View`: This node is responsible for displaying the garden view in the application. It has the `garden_view.gd` script attached to it.

- `Object Library`: This node is responsible for displaying the object library in the application. It is an instance of the `object_library.tscn` scene.

- `NotebookScene`: This node is responsible for displaying the notebook in the application. It is an instance of the `notebook.tscn` scene.

- `garden_inventory_popup` and `garden_schedule_popup`: These nodes are instances of the `garden_inventory_popup.tscn` and `garden_schedule_popup.tscn` scenes, respectively. They are used to display popups for the garden inventory and schedule.

The root node of the scene is `UI`, which has the `ui.gd` script attached to it. This script is responsible for managing the UI and handling user interactions. You can find more details about this script in its [documentation page](https://github.com/jake-mcg/better-garden-planner/wiki/ui-gd.md).

## Usage

The `UI` scene is used to manage the user interface of the application. It handles user interactions and updates the display of the UI components based on the state of the application.

Here is an example of how to use the `UI` scene:

```gdscript
# Load the UI scene
var ui_scene = load("res://assets/scenes/UI.tscn")

# Instance the UI scene
var ui = ui_scene.instance()

# Add the UI instance to the current scene
get_tree().get_root().add_child(ui)
```

In this example, the `UI` scene is loaded, instanced, and added to the current scene. The `UI` scene then manages the user interface and handles user interactions.