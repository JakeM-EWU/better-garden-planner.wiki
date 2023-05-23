## Title Screen

This scene represents the title screen of the application.

### Properties

- **Title** (Control): The root node of the title screen.
  - **TitleBanner** (Sprite2D): The banner image displayed on the title screen.
  - **Label** (Label): The label displaying the title text.
  - **NewButton** (Button): The button for creating a new project.
  - **LoadButton** (Button): The button for loading an existing project.
  - **Jump to UI** (Button): The button for toggling to the UI screen.
  - **GardenCreationPopup** (PackedScene): The instance of the garden creation popup.

- **Cow** (Node2D): The node representing a cow character.
  - **Sprite2D** (Sprite2D): The sprite of the cow character.
  - **AnimationTree** (AnimationTree): The animation tree for the cow character.
  - **AnimationPlayer** (AnimationPlayer): The animation player for the cow character.

- **Chicken** (Node2D): The node representing a chicken character.
  - **Sprite2D** (Sprite2D): The sprite of the chicken character.
  - **AnimationPlayer** (AnimationPlayer): The animation player for the chicken character.
  - **AnimationTree** (AnimationTree): The animation tree for the chicken character.

### Methods

- **_on_new_button_pressed**: Called when the "New Project" button is pressed.
- **_on_jump_to_ui_pressed**: Called when the "Jump to UI" button is pressed.

