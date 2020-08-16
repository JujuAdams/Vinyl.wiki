### `vinyl_play(source)`

**Returns:** [Sound instance](Sound-Instance) struct

|Argument|Name    |Purpose                                                                                                                             |
|--------|--------|------------------------------------------------------------------------------------------------------------------------------------|
|0       |`source`|[Source](Source) to play, either a [GameMaker audio asset](https://manual.yoyogames.com/#t=The_Asset_Editors%2FSounds.htm) or a Vinyl [pattern](Pattern)|

The sound instance is played in the buss defined by the template. If no buss is defined, then the sound will be played in the `"master"` buss.

&nbsp;

&nbsp;

### `vinyl_stop(soundInstance/buss)`

**Returns:** N/A (`undefined`)

|Argument|Name                |Purpose                                                                                     |
|--------|--------------------|--------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to stop playing. If a [buss](Buss) is specified, all child sounds/busses will also be stopped.|

In contrast to [`vinyl_stop_now()`](Functions-(Playback)#vinyl_stop_nowsoundinstancebuss), this function will not necessarily immediately stop playback. For [sound instances](Sound-Instance) with a fade out configured or [Loop](Loop-Pattern) patterns that have an `outro`, a sound will continuining playing after `vinyl_stop()` is called. You can check to see if a sound is stopping by calling [`vinyl_is_stopping()`](Functions-(Playback)#vinyl_is_stoppingsoundinstancebuss). Once a sound has totally finished all playback, it is considered "finished" and [`vinyl_is_finished()`](Functions-(Playback)#vinyl_is_finishedsoundinstancebuss) will now return `true`.

*N.B. A sound cannot be "stopping" and "finished" at the same time - it is one or the other.*

&nbsp;

&nbsp;

### `vinyl_stop_now(soundInstance/buss)`

**Returns:** N/A (`undefined`)

|Argument|Name                |Purpose                                                                                     |
|--------|--------------------|--------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to stop playing. If a [buss](Buss) is specified, all child sounds/busses will also be stopped.|

In contrast to [`vinyl_stop()`](Functions-(Playback)#vinyl_stopsoundinstancebuss), this function will stop the sound being played instantly. The sound will not fade out nor will an `outro` play if the sound was created from a [Loop](Loop-Pattern) pattern. Calling `vinyl_stop_now()` will set the sound to "finished" and [`vinyl_is_finished()`](Functions-(Playback)#vinyl_is_finishedsoundinstancebuss) will return `true`, but the sound is **not** considered ["stopping"](Functions-(Playback)#vinyl_is_stoppingsoundinstancebuss) and [`vinyl_is_stopping()`](Functions-(Playback)#vinyl_is_stoppingsoundinstancebuss) will return `false`.

&nbsp;

&nbsp;

### `vinyl_is_stopping(soundInstance/buss)`

**Returns:** Whether the sound is stopping playback (boolean), either due to a fade out or a [Loop](Loop-Pattern) `outro`

|Argument|Name                |Purpose                                                                                                                            |
|--------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to target. If a [buss](Buss) is specified, this function will return `true` only if *all* child sounds/busses are stopping|

A sound is considering "stopping" when [`vinyl_stop()`](Functions-(Playback)#vinyl_stopsoundinstancebuss) is called for it or its parent. Once a sound has finished fading out (or the outro has been played for [Loop](Loop-Pattern) patterns) then the sound is considered ["finished"](Functions-(Playback)#vinyl_stopsoundinstancebuss). If a sound has no fade out or `outro` then it'll finish immediately.

*N.B. A sound cannot be "stopping" and "finished" at the same time - it is one or the other.*

&nbsp;

&nbsp;

### `vinyl_is_finished(soundInstance/buss)`

**Returns:** Whether the sound has completely finished playing audio (boolean)

|Argument|Name                |Purpose                                                                                                                            |
|--------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------|
|0       |`soundInstance/buss`|Sound to target. If a [buss](Buss) is specified, this function will return `true` only if *all* child sounds/busses have finished|

A sound is considered "finished" once all playback has ended. If a sound is fading out or an [outro](Loop-Pattern) is playing, the sound is **not** considered finished.

Between [`vinyl_stop()`](Functions-(Playback)#vinyl_stopsoundinstancebuss) being called and a sound completely finishing playback, the sound is considered ["stopping"](Functions-(Playback)#vinyl_is_stoppingsoundinstancebuss). If a sound has no fade out or `outro` then it'll finish immediately.

*N.B. A sound cannot be "stopping" and "finished" at the same time - it is one or the other.*