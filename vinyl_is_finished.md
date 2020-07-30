`vinyl_is_finished(soundInstance/buss)`

**Returns:** Whether the sound has finished playing audio (boolean)

|Argument|Name                |Purpose                                                                                                                            |
|--------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to target. If a buss is specified, this function will return `true` only if *all* child sounds/busses have finished|