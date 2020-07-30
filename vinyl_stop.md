`vinyl_stop(soundInstance/buss)`

**Returns:** N/A (`undefined`)

|Argument|Name                |Purpose                                                                                     |
|--------|--------------------|--------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to stop playing. If a [buss](https://github.com/JujuAdams/vinyl/wiki/Buss) is specified, all child sounds/busses will also be stopped.|

In contrast to [`vinyl_stop_now()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop_now), this function will fade out the sound/buss being played (according to the how the target is configured).