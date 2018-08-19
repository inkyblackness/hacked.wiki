With the "[Level Control](https://github.com/inkyblackness/hacked/wiki/LevelControl)" window, you can select which level layout is displayed on the top-down view and what **level-global properties** are set for it. The level geometry itself can be edited in the here described "Level Tiles" Window:

Levels in System Shock are made out of tile maps and the editor provides a two dimensional top-down view of this map as well as a window for modifying **Tile Properties** of each of the maps tiles. While a map can have up to 64x64 tiles of space, only 62x62 are actually usable. It is advised to leave the outer tiles of the map untouched. To insert level content into the tile-map, the "[Level Objects](https://github.com/inkyblackness/hacked/wiki/LevelObjects)" window is used.

![hacked-20180707](https://user-images.githubusercontent.com/1508944/42413754-23291dee-8227-11e8-8931-dd266d589d42.png)

## Navigation
Navigating the tile maps is done with the mouse:
* Pan the map by pressing and holding the [primary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#primary-mouse-button) anywhere on the map, and then moving the mouse. Release the button to stop.
* Zooming is done with the _mouse wheel_.

## Tile Selection
Before tiles of the tile maps can be edited, tiles have to be selected first by various selection operations:
* Single click of the [primary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#primary-mouse-button) sets the selection to the tile that was clicked on. Any other tile is deselected.
* _Ctrl_ + single click of the [primary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#primary-mouse-button) toggles the selection of the clicked tile. Does not affect any other selection.
* _Shift_ + single click of the [primary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#primary-mouse-button) performs a mass-selection of all tiles between the currently clicked tile and the first selected tile. Any tile not in this selection is deselected.

## Level Tiles Window
The Level Tiles Window allows changing the map by editing its tiles through modifying various **Tile Properties** as listed below:

* **Tile Type** - Set the [Tile Type](https://github.com/inkyblackness/hacked/wiki/TileTypes) of the selected tiles
* **Floor Height** - Set the selected tiles _Floor-height_ on the **Level Height** range.
* **Ceiling Height** - Set the selected tiles _Ceiling-height_ on the **Level Height** range.
* **Slope Height** - Set the steepness of Slope-Tile slopes on the **Level Height** range.
* **Slope Control** - Set the dependency of Slope Tile slopes between _Floor_ and _Ceiling_. `CeilingReversed` sets slopes on opposite sides of a tiles _F_ and _C_. `CeilingMirrored` sets slopes on the same side of a tiles _F_ and _C_. `CeilingFlat` sets a slope on a tiles _F_ but not on _C_. `FloorFlat` sets a slope on a tiles _C_ but not _F_.
* **Music Index** - Set the index of the games music being played on the selected tiles
* **Texture View** - Display either _F-_, _C-_ or _W-textures_ of a tile on the map
* **Floor Texture** - Set the _F-texture_ for selected tiles
* **Floor Texture Rotation** - Set the rotation of tiles _F-texture_
* **Ceiling Texture** - Set the _C-texture_ for selected tiles
* **Ceiling Texture Rotation** - Set the rotation of the tiles _C-texture_
* **Wall Texture** - Set the _W-texture_ for selected tiles. A single tile can have 1 texture on all 4 sides, but this limit can be increased to 4 by using **Use Adjacent Wall Texture**
* **Wall Texture Offset** - Move a tiles _W-texture_ up or down on the **Level Height** range.
* **Use Adjacent Wall Texture** - Increase the displayed _W-textures_ limit of a tile to 4 by using applied _W-textures_ from neighbouring tiles
* **Wall Texture Pattern** - Allows to flip a tiles _W-texture_ horizontally (but not upside down)
* **Shadow View** - Show either _F_ or _C_ Light Shading on the tiles map
* **Floor Light** - Set the Light Shading of the selected tiles _F_
* **Ceiling Light** - Set the Light Shading of the selected tiles _C_
* **Deconstructed** - The engine has special handling for such tiles and plays a dedicated set of music for these.
* **Floor Hazard** - Set the _F-hazard_ of tiles as configured in [Level Control](https://github.com/inkyblackness/hacked/wiki/LevelControl)
* **Ceiling Hazard** - Set the _C-hazard_ of tiles as configured in [Level Control](https://github.com/inkyblackness/hacked/wiki/LevelControl)

> Undo/Redo operations that affected tiles restore the selection state of the operation.

> If the currently selected level is read-only, properties are only listed. If the level can be modified, controls allow modifications of these properties.