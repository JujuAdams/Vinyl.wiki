`vinyl_stop(soundInstance/group)`

**Returns:** N/A (`undefined`)

|Argument|Name                 |Purpose                                                                                         |
|--------|---------------------|------------------------------------------------------------------------------------------------|
|0       |`soundInstance/group`|Sound to stop playing. If a group is specified, all child sounds and group will also be stopped.|

In contrast to [`vinyl_stop_now()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop_now), this function will fade out the sound/buss being played (according to the how the target is configured).