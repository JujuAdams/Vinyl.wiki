**This function represents planned features for phase 2 of production.**

`vinyl_play_on(source, emitter)`

**Returns:** [Sound instance](https://github.com/JujuAdams/Vinyl/wiki/Sound-Instance) struct

|Argument|Name     |Purpose                                                                                                                             |
|--------|---------|------------------------------------------------------------------------------------------------------------------------------------|
|0       |`source` |Source to play, either a [GameMaker audio asset](https://manual.yoyogames.com/#t=The_Asset_Editors%2FSounds.htm) or a Vinyl template|
|1       |`emitter`|Emitter to use for playback                                                                                                         |

The sound instance is played in the group defined by the template. If no group is defined, then the sound will be played in the `"master"` group.