1. Add the Sprite to`Garden.tres`. This is the TileSet for the garden view.
2. Set the `ID` field to an unused number.
3. Create a new entry in `plant_data.json`. The following fields are required:
    1. `PlantingDateRangeStart`: `MM-DD`
    2. `PlantingDateRangeEnd`: `MM-DD`
    3. `SowingLocation`: `Indoors/Outdoors`
    4. `Notes`: `<additional information>`
    5. `Sprite Source ID`: `<ID from step 2>`
4. To verify your new object has been added, open the object library and attempt to place it.