# UI.tscn

`UI.tscn` is a scene that represents the user interface of the game.

## Nodes

- `UI`: The main UI node of the scene. It is of type `Node` and has a script attached to it.
- `Garden View`: A `TileMap` node representing the garden view. It displays the garden tiles.
- `Menu`: A `Control` node representing the menu UI.
- `MenuBarPanel`: A `PanelContainer` node containing the menu bar.
- `MenuBar`: A `MenuBar` node containing the menu options.
- `File`: A `PopupMenu` node representing the file menu options.
- `Edit`: A `PopupMenu` node representing the edit menu options.
- `Help`: A `PopupMenu` node representing the help menu options.
- `Action State Label`: A `Label` node for displaying the action state.
- `Object Library`: A `Control` node representing the object library.
- `LeftBarPanel`: A `PanelContainer` node containing the left bar UI elements.
- `TabContainer`: A `TabContainer` node containing the tabs in the left bar.
- `Notes`: A `VBoxContainer` node representing the notes tab in the left bar.
- `Spacer`: A `Control` node used for spacing in the UI layout.

## Scripts

- `ui.gd`: The script attached to the `UI` node. It handles the user interface functionality.