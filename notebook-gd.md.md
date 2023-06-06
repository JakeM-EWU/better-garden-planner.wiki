# notebook.gd

[View File](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scripts/notebook.gd)

The `notebook.gd` script extends the `Panel` class. This script is responsible for handling the notebook, including adding, deleting, and saving notes.

## Variables

- `notes`: A dictionary to store the notes. Keys are the note titles.

## Functions

### `_ready()`

This function is called when the node and its children have entered the scene tree.

### `on_notebook_updated(notebook_state)`

This function is called when the notebook is updated. It sets the `notes` dictionary to the new notebook state.

### `on_add_note_button_pressed()`

This function is called when the Add Note button is pressed. It adds a new note to the `notes` dictionary and the `NoteList` node.

### `on_delete_note_button_pressed()`

This function is called when the Delete Note button is pressed. It removes the selected note from the `notes` dictionary and the `NoteList` node.

### `on_save_button_pressed()`

This function is called when the Save button is pressed. It saves the changes to the selected note.

### `on_exit_button_pressed()`

This function is called when the Exit button is pressed. It closes the notebook.

### `open_notes()`

This function opens the notebook.

### `close_notes()`

This function closes the notebook and emits the `notebook_update_requested` signal with the current state of the `notes` dictionary.

### `_on_note_list_item_selected(index)`

This function is called when an item is selected in the `NoteList` node. It sets the text of the `NoteContentsEdit` and `NoteTitleEdit` nodes to the content and title of the selected note, respectively.

---