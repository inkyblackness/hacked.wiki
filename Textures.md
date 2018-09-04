To modify game-global properties of textures, as well as their bitmaps, use the "Textures" window.

![hacked-textureseditor](https://user-images.githubusercontent.com/1508944/44947219-234db000-ae0a-11e8-88d7-d866f0250796.png)

The game can handle up to 293 textures. The main game has 273 configured, and even less in actual use.
> There are a few textures that have properties, such as a name, yet no propert bitmaps (only a pink placeholder).

### Texts
Textures have a descriptive name, as well as a "use" text, that appears when double-clicking it in the game. For the most part, these use texts specify `X can't be used`, yet for some they provide a hint on how to actually use them.
> For example, the ladder texture (index 172), has use text `move into ladder while jumping`.

To copy the text to the clipboard, or change such a text by pasting from the clipboard, `click` with the [secondary mouse button](https://github.com/inkyblackness/hacked/wiki/Glossary#secondary-mouse-button) on either property, and select the corresponding action from the popup menu.

### Properties
These specify game-global behaviour.
In order to be able to change these properties, the file `textprop.dat` must be available in the loaded mod. When starting with a mod from scratch, copy the `textprop.dat` from the main game into the mod directory before loading it in the editor.
> Currently it is unknown whether and how the source-port variants handle modified texture property files.

### Bitmaps
Textures have bitmaps in four different sizes ([mipmaps](https://en.wikipedia.org/wiki/Mipmap)): Large (128x128), Medium (64x64), Small (32x32), and Icon (16x16).

For importing, refer to [Import Processors](https://github.com/inkyblackness/hacked/wiki/ImportProcessors#images--bitmaps) for conversion rules.
