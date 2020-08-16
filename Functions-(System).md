### `__vinyl_config()`

**Returns:** N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

This script holds a number of macros that customise the behaviour of Vinyl. `__vinyl_config()` never needs to be directly called in code, but the script and the macros it contains must be present in a project for Vinyl to work.

**You should edit this script to customise Vinyl for your own purposes.**

&nbsp;

&nbsp;

### `vinyl_system_end_step()`

**Returns:** N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

Must be called once every frame in the [End Step](https://manual.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FObject_Events.htm) event.

&nbsp;

&nbsp;

### `is_vinyl_sound_instance(value)`

**Returns:** Whether the given value is a Vinyl [sound instance](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) (boolean)

|Argument|Name   |Purpose       |
|--------|-------|--------------|
|0       |`value`|Value to check|

&nbsp;

&nbsp;

### `is_vinyl_pattern(value)`

**Returns:** Whether the given value is a Vinyl [pattern](Pattern) (boolean)

|Argument|Name   |Purpose       |
|--------|-------|--------------|
|0       |`value`|Value to check|

&nbsp;

&nbsp;

### `vinyl_global_asset_gain(asset, gain)`

**Returns:** N/A (`undefined`)

|Argument|Name   |Purpose                                                                                          |
|--------|-------|-------------------------------------------------------------------------------------------------|
|0       |`asset`|[GameMaker audio asset](https://manual.yoyogames.com/#t=The_Asset_Editors%2FSounds.htm) to target|
|1       |`gain` |Global gain value to set for the provided asset                                                  |