# Notebook Scene

The [Notebook Scene](https://github.com/jake-mcg/better-garden-planner/blob/main/assets/scenes/notebook.tscn) is a Godot scene that represents a notebook interface in the application. It allows users to create, edit, and manage notes.

## Nodes

The `NotebookScene` consists of several nodes:

- `NotebookTitle`: This is a `Label` node that displays the title of the notebook.
- `NoteList`: This is an `ItemList` node that displays a list of notes.
- `AddNoteButton`: This is a `Button` node that allows users to add a new note.
- `DeleteNoteButton`: This is a `Button` node that allows users to delete the selected note.
- `NoteTitleLabel`: This is a `Label` node that displays the label "Note Title" for the note title input field.
- `NoteTitleEdit`: This is a `LineEdit` node where users can enter the title of a note.
- `NoteContentsLabel`: This is a `Label` node that displays the label "Note Contents" for the note contents input field.
- `NoteContentsEdit`: This is a `TextEdit` node where users can enter the contents of a note.
- `SaveButton`: This is a `Button` node that allows users to save the current note.
- `ExitButton`: This is a `Button` node that allows users to exit the notebook scene.

## Scripts

The `NotebookScene` has two related scripts:

- `notebook.gd`: This script is responsible for managing the notebook scene and handling user interactions. It contains functions for adding, deleting, and saving notes. For more details, refer to the [notebook.gd documentation](https://github.com/jake-mcg/better-garden-planner/wiki/notebook-gd.md).
- `notebook_data.gd`: This script defines a data structure for storing note information and provides functions for accessing and modifying the note data. It is used by the `notebook.gd` script to handle note operations. For more details, refer to the [notebook_data.gd documentation](https://github.com/jake-mcg/better-garden-planner/wiki/notebook_data-gd.md).

## Usage

The `NotebookScene` allows users to create, edit, and manage notes. Users can add new notes, select and delete existing notes, and save changes to notes.

To use the `NotebookScene` in your application, follow these steps:

1. Load the `NotebookScene`:
   ```gdscript
   var notebook_scene = load("res://assets/scenes/notebook.tscn")
   ```

2. Instance the `NotebookScene`:
   ```gdscript
   var notebook_instance = notebook_scene.instance()
   ```

3. Add the `NotebookScene` instance to the current scene:
   ```gdscript
   get_tree().get_root().add_child(notebook_instance)
   ```

This will add the notebook interface to your application, allowing users to create and manage notes.

Note: Make sure to connect the necessary signals in your script to handle user interactions with the notebook interface, such as adding, deleting, and saving notes.

For more detailed usage instructions and information on the functions and properties of the `notebook.gd` and `notebook_data.gd` scripts, refer to their respective documentation pages: [notebook.gd documentation](https://github.com/jake-mcg/better-garden-planner/wiki/notebook-gd.md) and [notebook_data.gd documentation](https://github.com/jake-mcg/better-garden-planner/wiki/notebook_data-gd.md).