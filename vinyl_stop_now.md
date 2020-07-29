`vinyl_stop_now(soundInstance/buss)`

**Returns:** N/A (`undefined`)

|Argument|Name                |Purpose                                                                                     |
|--------|--------------------|--------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to stop playing. If a buss is specified, all child sounds/busses will also be stopped.|

In contrast to [`vinyl_stop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop), this function will stop the sound/buss being played instantly without any fade out that may have been configured.