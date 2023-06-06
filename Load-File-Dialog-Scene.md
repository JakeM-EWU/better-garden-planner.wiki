# Load File Dialog Scene

The [Load File Dialog Scene](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scenes/load_file_dialog.tscn) is a Godot scene that represents a file dialog in the application. This file dialog is used to select a file to open.

## Nodes

The `load_file_dialog` scene consists of a single node:

- `load_file_dialog`: This node is a `FileDialog` that is used to select a file to open. It has the `file_dialog.gd` script attached to it. This script is responsible for managing the file dialog and handling user interactions. You can find more details about this script in its [documentation page](https://github.com/jake-mcg/better-garden-planner/wiki/file_dialog-gd.md).

## Usage

The `load_file_dialog` scene is used to select a file to open in the application. It provides a user-friendly interface for navigating the file system and selecting a file.

Here is an example of how to use the `load_file_dialog` scene:

```gdscript
# Load the load_file_dialog scene
var load_file_dialog_scene = load("res://assets/scenes/load_file_dialog.tscn")

# Instance the load_file_dialog scene
var load_file_dialog = load_file_dialog_scene.instance()

# Add the load_file_dialog instance to the current scene
get_tree().get_root().add_child(load_file_dialog)
```

In this example, the `load_file_dialog` scene is loaded, instanced, and added to the current scene. The `load_file_dialog` scene then displays a file dialog that allows the user to select a file to open.