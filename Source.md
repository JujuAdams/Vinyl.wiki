A **Source** is something that Vinyl can play as a sound.

This is either:

1. A native [GameMaker audio asset](https://manual.yoyogames.com/#t=The_Asset_Editors%2FSounds.htm)
2. A Vinyl [template](https://github.com/JujuAdams/vinyl/wiki/Template)

If a GameMaker audio asset is used then Vinyl will play the sound as normal and will (by default) be played on the [`"master"` buss](https://github.com/JujuAdams/vinyl/wiki/Buss). The gain of the audio asset can be adjusted by using [`vinyl_global_asset_gain()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_global_asset_gain). Changing the buss that a GameMaker audio asset is played on can be adjusted by speci
