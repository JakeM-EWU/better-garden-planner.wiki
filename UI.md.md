## UI

This scene represents the user interface (UI) for the garden planner.

### Properties

- **UI** (Node): The root node of the UI.
- **Garden View** (TileMap): A tile map used to display the garden.
  - **Tile Set** (TileSet): The tile set used for the garden tiles.
  - **Format** (int): The format of the tile map.
  - **Layers**: The layers of the tile map.
- **Menu** (Control): A control node containing the menu options and panels.
- **VBoxContainer** (VBoxContainer): A container node for vertical layout.
- **MenuBarPanel** (PanelContainer): A panel container for the menu bar.
- **MenuBar** (MenuBar): A menu bar node.
- **File** (PopupMenu): A pop-up menu for file-related options.
- **Edit** (PopupMenu): A pop-up menu for edit-related options.
- **Help** (PopupMenu): A pop-up menu for help-related options.
- **Action State Label** (Label): A label displaying the current action state.
- **HBoxContainer** (HBoxContainer): A container node for horizontal layout.
- **Object Library** (Object Library scene): A scene containing the object library.
- **LeftBarPanel** (PanelContainer): A panel container for the left bar.
- **TabContainer** (TabContainer): A tab container for different tabs.
- **Notes** (VBoxContainer): A container for notes related to the garden.
- **Spacer** (Control): A control node used for spacing.

### Scripts

- **ui.gd**: The script associated with the `UI` node.
- **garden_view.gd**: The script associated with the `Garden View` tile map.

### Connections

- **tile_clicked**: Connected to the `_on_garden_view_tile_clicked` method in the UI script.
- **tile_deleted**: Connected to the `_on_garden_view_tile_deleted` method in the UI script.
- **tile_moved**: Connected to the `_on_garden_view_tile_moved` method in the UI script.
- **tile_placed**: Connected to the `_on_garden_view_tile_placed` method in the UI script.
- **id_pressed**: Connected to the `_on_file_id_pressed` and `_on_edit_id_pressed` methods in the UI script.
- **object_selected**: Connected to the `_on_object_library_object_selected` method in the UI script.

