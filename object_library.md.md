# Object Library Scene

The [Object Library Scene](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scenes/object_library.tscn) is a Godot scene that represents a library of objects or items that users can select and use in their garden planning.

## Nodes

The `Object Library` scene consists of the following nodes:

- `Object Library`: This is a `Control` node that acts as the parent node for the object library interface.
- `Object List`: This is an `ItemList` node that displays a list of objects available in the library. Users can select an object from the list to use in their garden planning.
- `Object Filter`: This is a `LineEdit` node that allows users to search for objects in the library by entering text. The list of objects will be filtered based on the entered search text.

## Script

The `Object Library` scene is associated with the `object_library.gd` script, which is responsible for managing the object library and handling user interactions. It provides functionality for populating the object list, filtering objects based on the search text, and handling object selection. For more details, refer to the [object_library.gd documentation](https://github.com/jake-mcg/better-garden-planner/wiki/object_library-gd.md).

## Usage

To use the `Object Library` scene in your application, follow these steps:

1. Load the `Object Library` scene:
   ```gdscript
   var object_library_scene = load("res://assets/scenes/object_library.tscn")
   ```

2. Instance the `Object Library` scene:
   ```gdscript
   var object_library_instance = object_library_scene.instance()
   ```

3. Add the `Object Library` instance to the current scene:
   ```gdscript
   get_tree().get_root().add_child(object_library_instance)
   ```

This will add the object library interface to your application, allowing users to select objects from the library for their garden planning.

Note: Make sure to connect the necessary signals in your script to handle user interactions with the object library interface, such as selecting objects from the list.

For more detailed usage instructions and information on the functions and properties of the `object_library.gd` script, refer to the [object_library.gd documentation](https://github.com/jake-mcg/better-garden-planner/wiki/object_library-gd.md).