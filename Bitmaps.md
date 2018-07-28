The "Bitmaps" window allos view and replacement of single-bitmaps of the game.

![hacked-20180723](https://user-images.githubusercontent.com/1508944/43097311-fefc8180-8ebb-11e8-8fa3-b925296a68c9.png)

Some bitmaps may be localized and would require a replacement for each language.
> Although supported, the main game doesn't make use of this: The MFD images of French or German still have English text on them.

When exporting, these images are written as `.png` files with a palette and a transparency flag.

When importing compatible files, the colors are matched to that of the game palette, and transparent pixels (those with an alpha value of 0) are mapped to palette index 0.

"Clearing" a bitmap replaces it with a 1x1 transparent image. "Removing" a bitmap removes the entry from the mod.
