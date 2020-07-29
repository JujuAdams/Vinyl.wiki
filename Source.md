A **Source** is something that Vinyl can play as a sound.

This is either:

1. a native [GameMaker audio asset](https://manual.yoyogames.com/#t=The_Asset_Editors%2FSounds.htm)
2. a Vinyl [template](https://github.com/JujuAdams/vinyl/wiki/Template)

The gain of a particular GameMaker audio asset can be adjusted across an entire project by using [`vinyl_global_asset_gain()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_global_asset_gain).

Because sources can be templates and templates play sources, this means it is possible to nest a template inside a template inside a template (and so on) to compound template behaviours together. This can be a highly powerful tool to achieve complex audio landscapes with minimal amounts of work.