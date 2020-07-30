`vinyl_multi(source, ...)`

**Returns:** [Multi](https://github.com/JujuAdams/vinyl/wiki/Multi-Pattern) struct

|Argument|Name      |Purpose                                                                            |
|--------|----------|-----------------------------------------------------------------------------------|
|0       |`source`  |A [source](https://github.com/JujuAdams/vinyl/wiki/Source) to be played            |
|[1]     |`[source]`|An additional [source](https://github.com/JujuAdams/vinyl/wiki/Source) to be played|
|...     |...       |...                                                                                |

Defines a [Multi](https://github.com/JujuAdams/vinyl/wiki/Multi-Pattern) pattern. This type of pattern will play all nested [sources](https://github.com/JujuAdams/vinyl/wiki/Source) simultaneously and can synchronize playback of [sources](https://github.com/JujuAdams/vinyl/wiki/Source).