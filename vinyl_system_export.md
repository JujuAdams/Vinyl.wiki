**This function represents planned features for phase 2 of production.**

`vinyl_system_export()`

**Returns:** String that encodes all pattern and buss definitions for the system

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

The function is intended to be used in conjunction with [`vinyl_system_import()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_system_import). Only patterns stored in the global struct [`vinyl_lib`](https://github.com/JujuAdams/vinyl/wiki/Pattern) will be serialised.