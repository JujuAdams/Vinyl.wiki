`vinyl_is_stopping(soundInstance/buss)`

**Returns:** Whether the [sound instance](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) is stopping (boolean)

|Argument|Name                |Purpose                                                                                                                            |
|--------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to target. If a [buss](https://github.com/JujuAdams/vinyl/wiki/Buss) is specified, this function will return `true` only if *all* child sounds/busses are stopping|