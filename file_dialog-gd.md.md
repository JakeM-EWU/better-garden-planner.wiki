# file_dialog.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/file_dialog.gd)

The `file_dialog.gd` script extends the `FileDialog` class. This script is responsible for handling file dialog operations, including selecting a file and handling file selection or cancellation events.

## Variables

- `default_path`: The default path for the file dialog. Set to "user://projects".

## Functions

### `_ready()`

This function is called when the node enters the scene tree. It sets the current directory of the file dialog and connects the `file_selected` and `canceled` signals to their respective functions.

### `on_file_selected(path:String)`

This function is called when a file is selected. It emits the `file_selected_or_cancelled` signal with the selected file path.

### `on_cancelled()`

This function is called when the file dialog is cancelled. It emits the `file_selected_or_cancelled` signal with an empty string.

---