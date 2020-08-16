### `vinyl_play(source)`

**Returns:** [Sound instance](https://github.com/JujuAdams/Vinyl/wiki/Sound-Instance) struct

|Argument|Name    |Purpose                                                                                                                             |
|--------|--------|------------------------------------------------------------------------------------------------------------------------------------|
|0       |`source`|[Source](https://github.com/JujuAdams/vinyl/wiki/Source) to play, either a [GameMaker audio asset](https://manual.yoyogames.com/#t=The_Asset_Editors%2FSounds.htm) or a Vinyl [pattern](https://github.com/JujuAdams/vinyl/wiki/Pattern)|

The sound instance is played in the buss defined by the template. If no buss is defined, then the sound will be played in the `"master"` buss.

&nbsp;

&nbsp;

### `vinyl_stop(soundInstance/buss)`

**Returns:** N/A (`undefined`)

|Argument|Name                |Purpose                                                                                     |
|--------|--------------------|--------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to stop playing. If a [buss](https://github.com/JujuAdams/vinyl/wiki/Buss) is specified, all child sounds/busses will also be stopped.|

In contrast to [`vinyl_stop_now()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop_now), this function will not necessarily immediately stop playback. For [sound instances](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) with a fade out configured or [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) patterns that have an `outro`, a sound will continuining playing after `vinyl_stop()` is called. You can check to see if a sound is stopping by calling [`vinyl_is_stopping()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping). Once a sound has totally finished all playback, it is considered "finished" and [`vinyl_is_finished()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_is_finished) will now return `true`.

*N.B. A sound cannot be "stopping" and "finished" at the same time - it is one or the other.*

&nbsp;

&nbsp;

### `vinyl_stop_now(soundInstance/buss)`

**Returns:** N/A (`undefined`)

|Argument|Name                |Purpose                                                                                     |
|--------|--------------------|--------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to stop playing. If a [buss](https://github.com/JujuAdams/vinyl/wiki/Buss) is specified, all child sounds/busses will also be stopped.|

In contrast to [`vinyl_stop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop), this function will stop the sound being played instantly. The sound will not fade out nor will an `outro` play if the sound was created from a [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) pattern. Calling `vinyl_stop_now()` will set the sound to "finished" and [`vinyl_is_finished()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_is_finished) will return `true`, but the sound is **not** considered ["stopping"](https://github.com/JujuAdams/Vinyl/wiki/vinyl_is_stopping) and [`vinyl_is_stopping()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_is_stopping) will return `false`.

&nbsp;

&nbsp;

### `vinyl_is_stopping(soundInstance/buss)`

**Returns:** Whether the sound is stopping playback (boolean), either due to a fade out or a [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) `outro`

|Argument|Name                |Purpose                                                                                                                            |
|--------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to target. If a [buss](https://github.com/JujuAdams/vinyl/wiki/Buss) is specified, this function will return `true` only if *all* child sounds/busses are stopping|

A sound is considering "stopping" when [`vinyl_stop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop) is called for it or its parent. Once a sound has finished fading out (or the outro has been played for [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) patterns) then the sound is considered ["finished"](https://github.com/JujuAdams/Vinyl/wiki/vinyl_is_finished). If a sound has no fade out or `outro` then it'll finish immediately.

*N.B. A sound cannot be "stopping" and "finished" at the same time - it is one or the other.*

&nbsp;

&nbsp;

### `vinyl_is_finished(soundInstance/buss)`

**Returns:** Whether the sound has completely finished playing audio (boolean)

|Argument|Name                |Purpose                                                                                                                            |
|--------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to target. If a [buss](https://github.com/JujuAdams/vinyl/wiki/Buss) is specified, this function will return `true` only if *all* child sounds/busses have finished|

A sound is considered "finished" once all playback has ended. If a sound is fading out or an [outro](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) is playing, the sound is **not** considered finished.

Between [`vinyl_stop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop) being called and a sound completely finishing playback, the sound is considered ["stopping"](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping). If a sound has no fade out or `outro` then it'll finish immediately.

*N.B. A sound cannot be "stopping" and "finished" at the same time - it is one or the other.*