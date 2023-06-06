# Save Project File Dialog

The [Save Project File Dialog](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scenes/save_file_dialog.tscn) is a Godot scene that represents a file dialog for saving a project. It allows users to specify a file name and location to save their project.

## Node

The `SaveProjectFileDialog` scene consists of the following node:

- `SaveProjectFileDialog`: This is a `FileDialog` node that provides the functionality for saving a project file. It displays a dialog window with options for specifying the file name, location, and format.

## Script

The `SaveProjectFileDialog` scene is associated with the `file_dialog.gd` script, which handles the logic for the file dialog and saving the project file. It provides functionality for setting the dialog title, position, size, and theme, as well as handling the save operation. For more details, refer to the [file_dialog.gd documentation](https://github.com/jake-mcg/better-garden-planner/wiki/file_dialog-gd.md).

## Usage

To use the `SaveProjectFileDialog` scene in your application, follow these steps:

1. Load the `SaveProjectFileDialog` scene:
   ```gdscript
   var save_file_dialog_scene = load("res://assets/scenes/save_file_dialog.tscn")
   ```

2. Instance the `SaveProjectFileDialog` scene:
   ```gdscript
   var save_file_dialog_instance = save_file_dialog_scene.instance()
   ```

3. Add the `SaveProjectFileDialog` instance to the current scene:
   ```gdscript
   get_tree().get_root().add_child(save_file_dialog_instance)
   ```

This will add the save file dialog to your application. Users can interact with the dialog to specify the file name, location, and format for saving their project.

Note: Make sure to connect the necessary signals in your script to handle user interactions with the save file dialog, such as saving the project file when the user confirms the save operation.

For more detailed usage instructions and information on the functions and properties of the `file_dialog.gd` script, refer to the [file_dialog.gd documentation](https://github.com/jake-mcg/better-garden-planner/wiki/file_dialog-gd.md).