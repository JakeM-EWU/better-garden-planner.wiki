# file_dialog.gd

`file_dialog.gd` extends `FileDialog` and is responsible for handling file selection or cancellation.

## Properties

- `default_path`: Exports a default path to the "projects" folder in the user directory.

## Signals

### `file_selected_or_cancelled(path:String)`
This signal wraps the underlying `FileDialog`'s `file_selected` and `cancelled` signals. Emits the selected file's path, or an empty string if cancelled.

## Methods

### `_ready()`
Sets the current directory of the dialog and connects the signals `file_selected` and `cancelled` to their respective handlers.

### `on_file_selected(path:String)`
Handler for the `file_selected` signal. Emits the `file_selected_or_cancelled` signal with the selected path.

### `on_cancelled()`
Handler for the `cancelled` signal. Emits the `file_selected_or_cancelled` signal with an empty string.
