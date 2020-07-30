`vinyl_is_stopping(soundInstance/buss)`

**Returns:** Whether the sound is stopping playback, either due to a fade out or a [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) `outro` (boolean)

|Argument|Name                |Purpose                                                                                                                            |
|--------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to target. If a [buss](https://github.com/JujuAdams/vinyl/wiki/Buss) is specified, this function will return `true` only if *all* child sounds/busses are stopping|

A sound is considering "stopping" when [`vinyl_stop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop) is called for it (either directly or via a [buss](https://github.com/JujuAdams/vinyl/wiki/Buss)). Once a sound has finished fading out (or the outro has been played for [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) patterns) then the sound is considered ["finished"](https://github.com/JujuAdams/Vinyl/wiki/vinyl_is_finished). If a sound has no fade out or `outro` then it'll finish immediately.

*N.B. A sound cannot be "stopping" and "finished" at the same time - it is one or the other.*