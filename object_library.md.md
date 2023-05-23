## Object Library

This scene represents an object library control used for displaying a list of objects.

### Properties

- **Object Library** (Control): The root node of the object library control.
  - **layout_mode** (int): The layout mode of the control. Set to `3` for anchored layout.
  - **anchors_preset** (int): The preset for setting the anchor positions of the control. Set to `0` for top-left.
  - **offset_right** (float): The offset from the right edge of the control's parent.
  - **offset_bottom** (float): The offset from the bottom edge of the control's parent.
  - **script** (Script): The script resource associated with the object library control.

- **Object List** (ItemList): The list control that displays the objects.
  - **top_level** (bool): Specifies whether the list control is a top-level control.
  - **layout_mode** (int): The layout mode of the list control. Set to `0` for free layout.
  - **offset_left** (float): The offset from the left edge of the list control's parent.
  - **offset_top** (float): The offset from the top edge of the list control's parent.
  - **offset_right** (float): The offset from the right edge of the list control's parent.
  - **offset_bottom** (float): The offset from the bottom edge of the list control's parent.
  - **theme_override_fonts/font** (Font): The font resource used for styling the text in the list control.
  - **theme_override_font_sizes/font_size** (int): The font size used for styling the text in the list control.

- **Object Filter** (LineEdit): The line edit control used for filtering the objects.
  - **clip_contents** (bool): Controls whether the contents of the line edit control are clipped.
  - **layout_mode** (int): The layout mode of the line edit control. Set to `0` for free layout.
  - **offset_right** (float): The offset from the right edge of the line edit control's parent.
  - **offset_bottom** (float): The offset from the bottom edge of the line edit control's parent.
  - **theme_override_fonts/font** (Font): The font resource used for styling the text in the line edit control.
  - **theme_override_font_sizes/font_size** (int): The font size used for styling the text in the line edit control.
  - **placeholder_text** (String): The text displayed as a placeholder when the line edit is empty.

### Signals

- **item_selected**: This signal is emitted when an item is selected in the object list.
- **text_changed**: This signal is emitted when the text in the object filter line edit control is changed.

### Methods

- **_on_object_list_item_selected**: This method is called when an item is selected in the object list.
- **_on_object_filter_text_changed**: This method is called when the text in the object filter line edit control is changed.

