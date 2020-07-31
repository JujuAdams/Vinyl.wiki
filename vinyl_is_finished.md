`vinyl_is_finished(soundInstance/buss)`

**Returns:** Whether the sound has completely finished playing audio (boolean)

|Argument|Name                |Purpose                                                                                                                            |
|--------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to target. If a [buss](https://github.com/JujuAdams/vinyl/wiki/Buss) is specified, this function will return `true` only if *all* child sounds/busses have finished|

A sound is considered "finished" once all playback has ended. If a sound is fading out or an [outro](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) is playing, the sound is **not** considered finished.

Between [`vinyl_stop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop) being called and a sound completely finishing playback, the sound is considered ["stopping"](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping). If a sound has no fade out or `outro` then it'll finish immediately.

*N.B. A sound cannot be "stopping" and "finished" at the same time - it is one or the other.*