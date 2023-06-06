# Title Screen

The [Title Screen](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scenes/title_screen.tscn) is a Godot scene that represents the main title screen of the game. It includes various elements such as banners, buttons, and character sprites.

## Nodes

The `Title Screen` scene consists of the following nodes:

- `Cow`: A `Node2D` representing a cow character in the scene.
- `Chicken`: A `Node2D` representing a chicken character in the scene.
- `Title`: A `Control` node representing the title banner and label.
- `NewButton`: A `Button` node representing the button for creating a new project.
- `LoadButton`: A `Button` node representing the button for loading a project.
- `GardenCreationPopup`: A `PackedScene` instance representing the garden creation popup window.
- `load_file_dialog`: A `PackedScene` instance representing the file dialog for loading a file.

## Textures

The `Title Screen` scene references various textures for sprites and buttons. Here are some of the notable textures used:

- `Grass hill tiles v.2.png`: A texture for grass hill tiles.
- `Grass tiles v.2.png`: A texture for grass tiles.
- `Paths.png`: A texture for paths.
- `Simple Milk and grass item.png`: A texture for milk and grass item.
- `Wood Bridge.png`: A texture for a wood bridge.
- `Basic Plants.png`: A texture for basic plants.
- `Basic Grass Biom things 1.png`: A texture for basic grass biom things.
- `Basic Furniture.png`: A texture for basic furniture.
- `Fruit+.png`: A texture for fruits.
- `Tilled Dirt.png`: A texture for tilled dirt.
- `Water.png`: A texture for water.
- `Fences.png`: A texture for fences.
- `free.png`: A texture for a free version.
- `Apple_Green.png`: A texture for a green apple.
- `Tools.png`: A texture for tools.
- `Basic tools and meterials.png`: A texture for basic tools and materials.
- `Free Cow Sprites.png`: A texture for a cow character.
- `Chicken_Sprite_Sheet_Light_Brown.png`: A texture for a chicken character.
- `Buttons_all_01.png`: A texture for buttons.

## Scripts

The `Title Screen` scene is associated with the `title_screen.gd` script, which handles the logic for the title screen. It provides functionality for button presses and manages the garden creation popup and file dialog. For more details, refer to the [title_screen.gd documentation](https://github.com/jake-mcg/better-garden-planner/wiki/title_screen-gd.md).

## Usage

To use the `Title Screen` scene in your game, follow these steps:

1. Load the `Title Screen` scene:
   ```gdscript
   var title_screen_scene = load("res://assets/scenes/title_screen.tscn")
   ```

2. Instance the `Title Screen` scene:
   ```gdscript
   var title_screen_instance = title_screen_scene.instance()
   ```

3. Add the `Title Screen` instance to the current scene:
   ```gdscript
   get_tree().get_root().add_child(title_screen_instance)
   ```

This will add the title screen to your game. Users can interact with the buttons to create a new project or load an existing project.

Note: Make sure to connect the necessary signals in your script to handle user interactions with the title screen, such as opening the garden creation popup or file dialog.

For more detailed usage instructions and

 information on the functions and properties of the `title_screen.gd` script, refer to the [title_screen.gd documentation](https://github.com/jake-mcg/better-garden-planner/wiki/title_screen-gd.md).