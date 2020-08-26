The "Project" window is the first window to work with when starting up. In this window, the currently active mod is controlled, as well as the list of static reference data.

The static reference data can be seen as the backdrop to the currently active mod. This may typically be the vanilla resources of the original game, which contain all the textures, texts, and other media. This data can not be modified if loaded as static data.
It is also possible to add other (resource) mods to this list.

The currently active mod is the one which allows modification, including addition and deletion.

## Files allowlist
The editor only loads/saves files with their original names, as expected by the engine. The editor does not support free-form filenames.
This is done to prevent side-effects of resources overriding each other if in different files (or backups).

## Editing scenarios
For the most part, there are two typical scenarios:
* Load the original resource files as static data, and work on a dedicated mod.
* Load the original resource files as the active mod

> For the time being, you'll most likely work with the original resource files as the active mod. This is because proper modding support still has to be aligned between the modern engines and the editor. And it ensures full compatibility with the classic engines.

### Dedicated mod
In this scenario you most likely want to create only a fan-mission (or conversion), with a small selection of changed files.

Here you have to start with an empty directory to store the "new" files in. This will typically be the `archive.dat` file and any text/audio resources of logs.

Benefits of this variant:
* The mod-folder will only contain the files of the resources you modify.
* You don't touch the original files

Downsides of this variant:
* Depending on what and how you change, this variant may require extra modding support by the engine. This is not available in the original variants.

> Despite this warning, for the general mod approach, this is the preferred one.
> Because the modding support is only required in special cases. For the typical fan-mission, this does not apply.

In this variant, you will have to load the vanilla resources as static data, in order to reference textures and so forth.

### Original resource files as the active mod
In this scenario, you don't need any static data, you only load the resource folder of the game as the active mod.

Benefits of this variant:
* Any additionally referenced resource is in all the files - you are essentially changing the original files.
* These modifications don't require any extra mod-support by the engine and are compatible even with the original version of DOS.

Downsides of this variant:
* You have to know which files you have to distribute (beware not to distribute all of them, only those with modified content).

## Loading vanilla resources

For example, when working with the SS:EE edition from Steam, load the `data` folder, typically located here: `...\Steam\steamapps\common\SS1EE\res\data`

> Note: If you want to work with the original (DOS) version, resources may be split up between a `cdrom` and a `hd` folder.
> If they are to be used as static data, first use the `cdrom`, then add the `hd` in order to give the HD resources preference.
> The editor can work with only one folder for the active mod. If you want to modify the vanilla resources here, copy all the resource files into one directory (which you'll load), and then separate them again when distributing.

## Save state
The title bar of the window shows when changes are pending to be saved.

When a mod-location has been determined (either by loading a mod, or manually saving the first time of a new mod), the editor auto-saves 5 seconds after the last change. This timer is reset for any change done during this time.

You can see a timer going down for the last three seconds in the title bar.

> You can collapse the window by `double-clicking` with the [primary mouse cursor](https://github.com/inkyblackness/hacked/wiki/Glossary#primary-mouse-button) on the title bar, to show only the title bar with this save state. `Double-click` again to restore the window.
