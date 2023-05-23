## Load File Dialog

This scene represents a file dialog window for opening a file.

### Properties

- **load_file_dialog** (FileDialog): The root node of the file dialog window.
  - **title** (String): The title displayed at the top of the file dialog window.
  - **position** (Vector2i): The position of the file dialog window.
  - **size** (Vector2i): The size of the file dialog window.
  - **visible** (bool): Controls the visibility of the file dialog window.
  - **theme** (Theme): The theme resource used for styling the file dialog window.
  - **ok_button_text** (String): The text displayed on the "Open" button.
  - **file_mode** (int): The file selection mode. Set to `0` for opening a single file.
  - **access** (int): The file access mode. Set to `2` for read-only access.
  - **script** (Script): The script resource associated with the file dialog.

### Signals

None.

### Methods

None.

