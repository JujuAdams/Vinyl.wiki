A **Queue** pattern plays [sources](https://github.com/JujuAdams/vinyl/wiki/Source) in a particular order as defined by the `sources[]` property. The index of the current [source](https://github.com/JujuAdams/vinyl/wiki/Source) being played is given by `playing_index`. `playing_index` and `sources[]` can be manipulated for queue [sound instances](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) as well, though be careful you don't try to play [sources](https://github.com/JujuAdams/vinyl/wiki/Source) that don't exist!

In normal operation, [sources](https://github.com/JujuAdams/vinyl/wiki/Source) will be played from the `0`th index to the `n-1`th index. A [source](https://github.com/JujuAdams/vinyl/wiki/Source) will start playing when the previous [source](https://github.com/JujuAdams/vinyl/wiki/Source) being played is [stopping](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping). Queues can be set to `loop`, `pop`, or `loop_on_last` - see below for explanation. 

&nbsp;

*Properties:*

|Name                 |Intent                                                                                |
|---------------------|--------------------------------------------------------------------------------------|
|**Common**           |                                                                                      |
|`buss`               |[Buss](https://github.com/JujuAdams/vinyl/wiki/Buss) for playback. If this variable isn't set, `"master"` will be used         |
|`gain`               |Base gain                                                                      |
|`gain_variance_min`  |Lower bound of gain variation (relative to `gain`)                             |
|`gain_variance_max`  |Upper bound of gain variation (relative to `gain`)                             |
|`pitch`              |Base pitch                                                                     |
|`pitch_variance_min` |Lower bound of pitch variation (relative to `pitch`)                           |
|`pitch_variance_max` |Upper bound of pitch variation (relative to `pitch`)                           |
|`time_fade_in`       |Time taken to fade the pattern in (in milliseconds)<br>Use `undefined` or a negative number for no fade in |
|`time_fade_out`      |Time taken to fade the pattern in (in milliseconds)<br>Use `undefined` or a negative number for no fade out|
|**Specific**         |                                                                               |
|`sources[]`          |Array of [sources](https://github.com/JujuAdams/Vinyl/wiki/Source)             |
|`playing_index`      |The index of `sources[]` that is currently playing                             |
|`loop`               |When set to `true`, the queue will start playing the first source in its `sources` array when the final source has [finished](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_finished) or is [stopping](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping)|
|`pops`               |When set to `true`, the queue will remove a [source](https://github.com/JujuAdams/Vinyl/wiki/Source) from its `sources` array when the [source](https://github.com/JujuAdams/Vinyl/wiki/Source) has [finished](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_finished) or is [stopping](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping)<br>*(This behaviour will force `loop` to `false`)*|
|`loop_on_last`       |When set to `true`, the queue will loop a [source](https://github.com/JujuAdams/Vinyl/wiki/Source) if it is the only [source](https://github.com/JujuAdams/Vinyl/wiki/Source) in the `sources` array<br>*(This behaviour will force both `loop` and `pops` to `true`)*|

&nbsp;

Bear in mind that if a queue pattern has `pop` or `loop_on_last` set to `true`, it will not replay the entire queue when nested inside a [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern) pattern. For example:

```GML
var _queue = vinyl_queue(snd_a, snd_b, snd_c);
_queue.pop = true;
var _loop = vinyl_loop(_queue);
vinyl_play(_loop);
```

Once `snd_c` has [finished](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_finished), the `sources[]` array (see below) is empty and the queue [sound instance](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) is now considered [finished](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_finished) as a whole. Normally, one would expect the loop behaviour of [`vinyl_loop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_loop) to restart the queue in this situation, but given that the queue's `sources[]` array is empty, there is nothing to play. Thus, the outer loop pattern is also [finished](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_finished).