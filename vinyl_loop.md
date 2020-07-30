`vinyl_loop(intro, loop, outro)`

**Returns:** [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) pattern struct

|Argument|Name   |Purpose                                                                                                                |
|--------|-------|-----------------------------------------------------------------------------------------------------------------------|
|0       |`intro`|[Source](https://github.com/JujuAdams/vinyl/wiki/Source) to play first. Use `undefined` or an empty string for no intro|
|1       |`loop` |[Source](https://github.com/JujuAdams/vinyl/wiki/Source) to loop until the [sound instance](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) is stopped                   |
|2       |`outro`|[Source](https://github.com/JujuAdams/vinyl/wiki/Source) to play last. Use `undefined` or an empty string for no outro |

Defines a [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) pattern. This type of pattern loops the given [source](https://github.com/JujuAdams/vinyl/wiki/Source) and will bookend the loop with an intro and/or outro.

&nbsp;

Alternatively, only one argument can be provided to this function to loop a single [source](https://github.com/JujuAdams/vinyl/wiki/Source) without an intro or outro. This is conceptually the same as executing `vinyl_loop(undefined, source, undefined)`.


|Argument|Name    |Purpose                                                                                                                |
|--------|--------|-----------------------------------------------------------------------------------------------------------------------|
|0       |`source`|[Source](https://github.com/JujuAdams/vinyl/wiki/Source) to loop until the [sound instance](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) is stopped                   |