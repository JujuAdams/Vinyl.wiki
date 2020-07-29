A **Source** is something that Vinyl can play as a sound.

This is either:

1. a Native [GameMaker audio asset](https://manual.yoyogames.com/#t=The_Asset_Editors%2FSounds.htm)
2. a Vinyl [template](https://github.com/JujuAdams/vinyl/wiki/Template)

If a GameMaker audio asset is used as a source then Vinyl will play the sound as normal. The gain of a particular GameMaker audio asset can be adjusted across an entire project by using [`vinyl_global_asset_gain()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_global_asset_gain).

