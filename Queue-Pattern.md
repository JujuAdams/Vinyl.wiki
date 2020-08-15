A **Queue** pattern plays [sources](https://github.com/JujuAdams/vinyl/wiki/Source) in a particular order as defined by the `sources[]` property. The index of the current [source](https://github.com/JujuAdams/vinyl/wiki/Source) being played is given by `playing_index`. `playing_index` and `sources[]` can be manipulated for queue [sound instances](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) as well, though be careful you don't try to play [sources](https://github.com/JujuAdams/vinyl/wiki/Source) that don't exist!

In normal operation, [sources](https://github.com/JujuAdams/vinyl/wiki/Source) will be played from the `0`th index to the `n-1`th index. A [source](https://github.com/JujuAdams/vinyl/wiki/Source) will start playing when the previous [source](https://github.com/JujuAdams/vinyl/wiki/Source) being played is [stopping](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping). Queues can be set to `loop`, `pop`, or `loop_on_last` - see below for explanation.

&nbsp;

*Properties:*

|Name                 |Intent                                                                                |
|---------------------|--------------------------------------------------------------------------------------|
|[**Common**](Pattern)|[Shared properties across all patterns](Pattern)                               |
|**Specific**         |                                                                               |
|`sources[]`          |Array of [sources](https://github.com/JujuAdams/Vinyl/wiki/Source)             |
|`playing_index`      |The index of `sources[]` that is currently playing                             |
|`loop`               |When set to `true`, the queue will start playing the first source in its `sources` array when the final source has [finished](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_finished) or is [stopping](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping)|
|`pops`               |When set to `true`, the queue will remove a [source](https://github.com/JujuAdams/Vinyl/wiki/Source) from its `sources` array when the [source](https://github.com/JujuAdams/Vinyl/wiki/Source) has [finished](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_finished) or is [stopping](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping)|
|`loop_on_last`       |When set to `true`, the queue will loop a [source](https://github.com/JujuAdams/Vinyl/wiki/Source) if it is the only member of the `sources` array|