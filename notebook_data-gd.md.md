# NotebookData Class

The `NotebookData` class extends the `Node` class in Godot. It is responsible for managing the data of the notebook in the application. This includes updating the notebook data, saving the data to a file, and loading the data from a file.

## Properties

- `_notebook_data`: A dictionary that stores the data of the notebook. It is initialized as an empty dictionary.

## Methods

- `update_notebook_data(new_notebook_state:Dictionary)`: This method takes in a dictionary of notes and sets the state of the notebook to a copy of the passed-in dictionary. It then emits a `GardenSignalBus.notebook_updated` signal to alert the UI of the change.

- `save_to_file(file:FileAccess)`: This method takes in a `FileAccess` object and saves the notebook's data to that file. The data is stored as a variable in the file.

- `load_from_file(file:FileAccess)`: This method takes in a `FileAccess` object, loads a notebook dictionary from the file, and updates the `_notebook_data` property with the loaded data.

## Usage

The `NotebookData` class is used to manage the data of the notebook in the application. It provides methods to update the notebook data, save the data to a file, and load the data from a file. The `update_notebook_data` method also emits a signal to alert the UI of any changes to the notebook data.

Here is an example of how to use the `NotebookData` class:

```gdscript
var notebook_data = NotebookData.new()

# Update the notebook data
var new_notebook_state = {"note1": "This is note 1", "note2": "This is note 2"}
notebook_data.update_notebook_data(new_notebook_state)

# Save the notebook data to a file
var file = FileAccess.open("path/to/file", FileAccess.WRITE)
notebook_data.save_to_file(file)
file.close()

# Load the notebook data from a file
file = FileAccess.open("path/to/file", FileAccess.READ)
notebook_data.load_from_file(file)
file.close()
```

In this example, the `NotebookData` class is used to update the notebook data, save the data to a file, and load the data from a file. The `update_notebook_data` method also emits a signal to alert the UI of any changes to the notebook data.