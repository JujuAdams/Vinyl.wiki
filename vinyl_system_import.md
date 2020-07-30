**This function represents planned features for phase 2 of production.**

`vinyl_system_import(string)`

**Returns:** N/A (`undefined`)

|Argument|Name    |Purpose                                                                                                                                      |
|--------|--------|---------------------------------------------------------------------------------------------------------------------------------------------|
|0       |`string`|System definition as a string, typically returned from [`vinyl_system_export()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_system_export)|

This function will stop all audio playback and completely remove existing [patterns](https://github.com/JujuAdams/vinyl/wiki/Pattern) in the global struct [`vinyl_lib`](https://github.com/JujuAdams/vinyl/wiki/Pattern). All existing [busses](https://github.com/JujuAdams/vinyl/wiki/Buss) will also be cleared and replaced.