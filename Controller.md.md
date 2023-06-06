# Controller Scene

The [`Controller` scene](https://github.com/jake-mcg/better-garden-planner/wiki/controller-gd.md) is a Godot scene that serves as the main controller for the application. It contains the main nodes that manage the state of the application and handle user interactions.

## Nodes

The `Controller` scene consists of the following nodes:

- `Controller`: This is the root node of the scene. It is a `Node` type and has the `controller.gd` script attached to it. This script is responsible for controlling the main logic of the application.

- `Garden`: This is a child node of the `Controller` node. It is a `Node` type and has the `Garden.gd` script attached to it. This script is responsible for managing the state of the garden in the application.

- `NotebookData`: This is a child node of the `Garden` node. It is a `Node` type and has the `notebook_data.gd` script attached to it. This script is responsible for managing the data of the notebook in the application.

- `UI`: This is a child node of the `Controller` node. It is an instance of the `UI.tscn` scene. This scene is responsible for managing the user interface of the application.

## Usage

The `Controller` scene is used as the main controller for the application. It manages the state of the application and handles user interactions. The `Controller` node controls the main logic of the application, the `Garden` node manages the state of the garden, the `NotebookData` node manages the data of the notebook, and the `UI` node manages the user interface.

Here is an example of how to use the `Controller` scene:

```gdscript
# Load the Controller scene
var controller_scene = load("res://assets/scenes/Controller.tscn")

# Instance the Controller scene
var controller = controller_scene.instance()

# Add the Controller instance to the current scene
get_tree().get_root().add_child(controller)
```

In this example, the `Controller` scene is loaded, instanced, and added to the current scene. The `Controller` scene then manages the state of the application and handles user interactions.