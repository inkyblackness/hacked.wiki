Levels in System Shock are made out of tile maps. While a map can have up to 64x64 tiles of space, only 62x62 are actually usable.

To modify a map layout, the editor provides a two dimensional top-down view of the level, as well as a window for modifying properties of tiles.

![hacked-20180707](https://user-images.githubusercontent.com/1508944/42413754-23291dee-8227-11e8-8931-dd266d589d42.png)

Navigation is done with the mouse:
* Pan the map by pressing and holding the [primary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#primary-mouse-button) anywhere on the map, and then moving the mouse. Release the button to stop.
* Zooming is done with the `mouse wheel`.

To view and modify the properties of a tile, the following selection operations are possible:
* Single click of the [primary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#primary-mouse-button) sets the selection to the tile that was clicked on. Any other tile is deselected.
* `Ctrl` + single click of the [primary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#primary-mouse-button) toggles the selection of the clicked tile. Does not affect any other selection.
* `Shift` + single click of the [primary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#primary-mouse-button) performs a mass-selection of all tiles between the currently clicked tile and the first selected tile. Any tile not in this selection is deselected.

> Undo/Redo operations that affected tiles restore the selection state of the operation.

Properties of selected tiles are displayed in the "Level Tiles" Window.
If the currently selected level is read-only, properties are only listed. If the level can be modified, controls allow modifications of these properties.
