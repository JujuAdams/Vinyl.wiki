`vinyl_stop(soundInstance/buss)`

**Returns:** N/A (`undefined`)

|Argument|Name                |Purpose                                                                                     |
|--------|--------------------|--------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to stop playing. If a [buss](https://github.com/JujuAdams/vinyl/wiki/Buss) is specified, all child sounds/busses will also be stopped.|

In contrast to [`vinyl_stop_now()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop_now), this function will not necessarily immediately stop playback. For [sound instances](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) with a fade out configured or [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) patterns that have an `outro`, a sound will continuining playing after `vinyl_stop()` is called. You can check to see if a sound is stopping by calling [`vinyl_is_stopping()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping). Once a sound has totally finished all playback, it is considered "finished" and [`vinyl_is_finished()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_is_finished) will now return `true`.

*N.B. A sound cannot be "stopping" and "finished" at the same time - it is one or the other.*