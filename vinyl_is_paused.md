**This function represents planned features for phase 2 of production.**

`vinyl_is_paused(soundInstance/group)`

**Returns:** Whether the sound has been paused (boolean)

|Argument|Name                 |Purpose                                                                                                                            |
|--------|---------------------|-----------------------------------------------------------------------------------------------------------------------------------|
|0       |`soundInstance/group`|Sound to target. If a group is specified, this function will return `true` only if *all* child sounds and groups have been paused.|