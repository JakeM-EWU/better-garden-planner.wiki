# Garden Scene

The [Garden Scene](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scenes/Garden.tscn) is a Godot scene that represents the garden in the application. It contains the main node that manages the state of the garden and handles garden-related operations.

## Nodes

The `Garden` scene consists of a single node:

- `Garden`: This is the root node of the scene. It is a `Node` type and has the `Garden.gd` script attached to it. This script is responsible for managing the state of the garden, including the placement of objects, saving and loading the garden state, and emitting signals related to garden events. You can find more details about this script in its [documentation page](https://github.com/jake-mcg/better-garden-planner/wiki/Garden-gd.md).

## Usage

The `Garden` scene is used to represent the garden in the application. It manages the state of the garden and handles garden-related operations. The `Garden` node controls the main logic of the garden, including the placement of objects, saving and loading the garden state, and emitting signals related to garden events.

Here is an example of how to use the `Garden` scene:

```gdscript
# Load the Garden scene
var garden_scene = load("res://assets/scenes/Garden.tscn")

# Instance the Garden scene
var garden = garden_scene.instance()

# Add the Garden instance to the current scene
get_tree().get_root().add_child(garden)
```

In this example, the `Garden` scene is loaded, instanced, and added to the current scene. The `Garden` scene then manages the state of the garden and handles garden-related operations.