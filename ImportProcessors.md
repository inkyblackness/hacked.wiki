This page describes how various media files are imported and matched to resource formats.

## Images / Bitmaps
The engine uses bitmapped images with a palette of 256 colors. While cutscenes can use palettes on their own, in-game graphics all share the same palette. This palette is stored in exported images.

When importing images, the following rules apply:
* **If** the imported image is a paletted image AND the palette RGB values match those of the game's palette, **only** then the pixel indices are taken literally for import.
* In all other cases (palette doesn't match, or images with higher color resolution), then the color of each pixel will be matched to the closest fitting color of the game's palette, *except* for the animated palette entries. Colors with an alpha value of 0 will be taken for the transparent index in this case.

This means, in case you want to stay pixel-perfect and/or you want to make use of palette animation, then you need to re-use the exact palette as the game uses. Otherwise, a near-matching algorithm is used by the editor.
