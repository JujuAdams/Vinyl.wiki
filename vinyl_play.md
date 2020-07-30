`vinyl_play(source)`

**Returns:** [Sound instance](https://github.com/JujuAdams/Vinyl/wiki/Sound-Instance) struct

|Argument|Name    |Purpose                                                                                                                             |
|--------|--------|------------------------------------------------------------------------------------------------------------------------------------|
|0       |`source`|[Source](https://github.com/JujuAdams/vinyl/wiki/Source) to play, either a [GameMaker audio asset](https://manual.yoyogames.com/#t=The_Asset_Editors%2FSounds.htm) or a Vinyl [pattern](https://github.com/JujuAdams/vinyl/wiki/Pattern)|

The sound instance is played in the buss defined by the template. If no buss is defined, then the sound will be played in the `"master"` buss.