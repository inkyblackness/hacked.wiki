The "Archive" window is the starting point for any fan-mission. It controls which levels are saved in the `archive.dat` file as well as allows to add or remove a level from being part of the active mod. 

### Levels
The level list displays the 16 possible and in the `archive.dat` saved levels (`0` for the first and `15` for the last level):
* a green number symbolises that the selected level is part of the active mod and "cleared"
* _(not in mod, read-only)_ symbolises that the selected level is not part of the active mod and "removed"

The two **Clear** and **Remove** buttons feature specific functions that alter the availability of the levels in the active mod and how they are stored in the `archive.dat` file. Both actions can be undone.

### Clear Level
The **Clear** button resets the selected levels data to default settings. This allows to build a level from scratch. Furthermore it adds the selected level to the active mod. It is also used when you want to add a previously by the **Remove** button deactivated level back to the active mod.

In summary, the **Clear** button provides three functions:
* to clear (reset) a levels level-global settings, level tiles and level objects which allows to rebuild the selected level from scratch
* to add a level to the active mod by "clearing" it
* to add a previous by the **Remove** button "removed" level back into the active mod by "clearing" it

> To select the "cleared" level that you want to edit for the active mod, use the "[Level Control](https://github.com/inkyblackness/hacked/wiki/LevelControl)" window.

### Remove Level
The **Remove** button removes the level from the `archive.dat`. Removed levels can not be edited and not part of the active mod. To be able to edit a "removed" level again and make it part of the active mod, the **Clear** button must be used to add it back to the `archive.dat`.

> A [classic game engine](https://github.com/inkyblackness/hacked/wiki/Glossary#classic-engine) always starts the game on level 1, so the editor indicates a missing level 1 by highlighting it in red.

> The NDS "Source Port", which is a [compatible game engine](https://github.com/inkyblackness/hacked/wiki/Glossary#compatible-engine), allows to load "cleared" and in the mod active levels. While original level data is loaded for "removed" levels instead.