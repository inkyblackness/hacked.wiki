While the geometry of the level is defined in the [Tile Map](TileMap), the content is specified with `Level Objects`.

Each level can store a finite amount of such objects. Furthermore, there is a separate limit per object class.

To change the content of a level, the upside-down view of the map also shows an icon for each object in the level. A separate window then shows the properties of selected level objects.

### Selection
To view and modify the properties of one or more level objects, the following selection operations are possible:
* Single click of the [primary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#primary-mouse-button) sets the selection to object that was clicked on. Any other object is deselected.
* `Ctrl` + single click of the [primary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#primary-mouse-button) toggles the selection of the clicked object. Does not affect any other selection.

Note: changing the selection of a tile also affects the selection of objects. When a tile is selected, all its contained objects are selected as well. When a tile is deselected, all its contained objects are deselected as well.

> When there are several level objects close together (or even stacked upon each other), pressing and holding the `Ctrl` key while using the `mousewheel` will switch through the nearby objects, including the underlying tile. This can then be combined with `Ctrl` + single clicking (or just single clicking) for selection.

### Creation / Deletion
To add a new object to the level, select the class and type, and then do a single click of the [secondary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#secondary-mouse-button) (the right button by default). The object will be placed at the position of the mouse cursor, roughly at the base floor level.

> Be sure to watch out for the level-specific limits on objects. The class selection also shows how many objects of the class are in the level / possible.

To remove an object, have at least one selected and click the `Delete` button.
