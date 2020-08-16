### `vinyl_loop(intro, loop, outro)`

**Returns:** [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) pattern struct

|Argument|Name   |Purpose                                                                                                                |
|--------|-------|-----------------------------------------------------------------------------------------------------------------------|
|0       |`intro`|[Source](https://github.com/JujuAdams/vinyl/wiki/Source) to play first. Use `undefined` or an empty string for no intro|
|1       |`loop` |[Source](https://github.com/JujuAdams/vinyl/wiki/Source) to loop until the [sound instance](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) is stopped                   |
|2       |`outro`|[Source](https://github.com/JujuAdams/vinyl/wiki/Source) to play last. Use `undefined` or an empty string for no outro |

Defines a [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) pattern. This type of pattern loops the given [source](https://github.com/JujuAdams/vinyl/wiki/Source) and will bookend the loop with an intro and/or outro.

*N.B. The `intro` and `outro` [sources](https://github.com/JujuAdams/vinyl/wiki/Source) will **never loop** even if they have their `loop` property set to `true` or they're wrapped in `vinyl_loop()`*

&nbsp;

Alternatively, only one argument can be provided to this function to loop a single [source](https://github.com/JujuAdams/vinyl/wiki/Source) without an intro or outro. This is conceptually the same as executing `vinyl_loop(undefined, source, undefined)`.


|Argument|Name    |Purpose                                                                                                                |
|--------|--------|-----------------------------------------------------------------------------------------------------------------------|
|0       |`source`|[Source](https://github.com/JujuAdams/vinyl/wiki/Source) to loop until the [sound instance](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) is stopped                   |

&nbsp;

&nbsp;

### `vinyl_random(source, ...)`

**Returns:** [Random](https://github.com/JujuAdams/vinyl/wiki/Random-Pattern) struct

|Argument|Name      |Purpose                                                                                               |
|--------|----------|------------------------------------------------------------------------------------------------------|
|0       |`source`  |A [source](https://github.com/JujuAdams/vinyl/wiki/Source) that can be chosen for playback            |
|[1]     |`[source]`|An additional [source](https://github.com/JujuAdams/vinyl/wiki/Source) that can be chosen for playback|
|...     |...       |...                                                                                                   |

Defines a [Random](https://github.com/JujuAdams/vinyl/wiki/Random-Pattern) pattern. This type of pattern plays a random [source](https://github.com/JujuAdams/Vinyl/wiki/Source) from the defined collection.

&nbsp;

&nbsp;

### `vinyl_queue(source, ...)`

**Returns:** [Queue](https://github.com/JujuAdams/vinyl/wiki/Queue-Pattern) struct

|Argument|Name      |Purpose                                                                |
|--------|----------|-----------------------------------------------------------------------|
|0       |`source`  |First [source](https://github.com/JujuAdams/vinyl/wiki/Source) to play |
|[1]     |`[source]`|Second [source](https://github.com/JujuAdams/vinyl/wiki/Source) to play|
|...     |...       |...                                                                    |

Defines a [Queue](https://github.com/JujuAdams/vinyl/wiki/Queue-Pattern) pattern. This type of pattern plays [sources](https://github.com/JujuAdams/vinyl/wiki/Source) in the defined order.

&nbsp;

&nbsp;

### `vinyl_multi(source, ...)`

**Returns:** [Multi](https://github.com/JujuAdams/vinyl/wiki/Multi-Pattern) struct

|Argument|Name      |Purpose                                                                            |
|--------|----------|-----------------------------------------------------------------------------------|
|0       |`source`  |A [source](https://github.com/JujuAdams/vinyl/wiki/Source) to be played            |
|[1]     |`[source]`|An additional [source](https://github.com/JujuAdams/vinyl/wiki/Source) to be played|
|...     |...       |...                                                                                |

Defines a [Multi](https://github.com/JujuAdams/vinyl/wiki/Multi-Pattern) pattern. This type of pattern will play all nested [sources](https://github.com/JujuAdams/vinyl/wiki/Source) simultaneously and can synchronize playback of [sources](https://github.com/JujuAdams/vinyl/wiki/Source).