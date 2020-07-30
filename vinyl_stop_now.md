`vinyl_stop_now(soundInstance/buss)`

**Returns:** N/A (`undefined`)

|Argument|Name                |Purpose                                                                                     |
|--------|--------------------|--------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to stop playing. If a [buss](https://github.com/JujuAdams/vinyl/wiki/Buss) is specified, all child sounds/busses will also be stopped.|

In contrast to [`vinyl_stop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop), this function will stop the sound being played instantly. The sound will not fade out nor will an `outro` play if the sound was created from a [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) pattern. Calling `vinyl_stop_now()` will set the sound to "finished" and [`vinyl_is_finished()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_is_finished) will return `true`, but the sound is **not** considered ["stopping"](https://github.com/JujuAdams/Vinyl/wiki/vinyl_is_stopping) and [`vinyl_is_stopping()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_is_stopping) will return `false`.