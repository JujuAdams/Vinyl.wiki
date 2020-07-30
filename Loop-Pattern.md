A **Loop** pattern has three input [sources](https://github.com/JujuAdams/Vinyl/wiki/Source): an `intro`, a `loop`, and an `outro`.

When a Loop pattern is played using [`vinyl_play()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_play), a new [sound instance](https://github.com/JujuAdams/Vinyl/wiki/Sound-Instance) is created. The sound instance will first play the `intro` source. Once the `intro` source has finished playing (or if none exists) then the `loop` source will play. The `loop` source will be played indefinitely until [`vinyl_stop()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_stop) is called targeting the sound instance. After the sound instance has been directed to stop playing, the sound instance will play the `outro` source at the end of the next loop of the `loop` source.

*N.B. The `intro` and `outro` [sources](https://github.com/JujuAdams/vinyl/wiki/Source) will **never loop** even if they have their `loop` property set to `true` or they're wrapped in [`vinyl_loop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_loop).*

The following combinations of [sources](https://github.com/JujuAdams/vinyl/wiki/Source) are valid:
1. `loop`
2. `intro -> loop`
3. `loop -> outro`
4. `intro -> loop -> outro`

&nbsp;

*Properties:*

|Name                 |Intent                                                                         |
|---------------------|-------------------------------------------------------------------------------|
|**Common**           |                                                                               |
|`buss`               |[Buss](https://github.com/JujuAdams/vinyl/wiki/Buss) for playback. If this variable isn't set, `"master"` will be used         |
|`gain`               |Base gain                                                                      |
|`gain_vary_min`      |Lower bound of gain variation (relative to `gain`)                             |
|`gain_vary_max`      |Upper bound of gain variation (relative to `gain`)                             |
|`pitch`              |Base pitch                                                                     |
|`pitch_vary_min`     |Lower bound of pitch variation (relative to `pitch`)                           |
|`pitch_vary_max`     |Upper bound of pitch variation (relative to `pitch`)                           |
|`time_fade_in`       |Time taken to fade the pattern in (in milliseconds)<br>Use `undefined` or a negative number for no fade in |
|`time_fade_out`      |Time taken to fade the pattern in (in milliseconds)<br>Use `undefined` or a negative number for no fade out|
|**Specific**         |                                                                               |
|`intro`              |Intro [source](https://github.com/JujuAdams/Vinyl/wiki/Source)                 |
|`loop`               |Loop [source](https://github.com/JujuAdams/Vinyl/wiki/Source)                  |
|`outro`              |Outro [source](https://github.com/JujuAdams/Vinyl/wiki/Source)                 |
|`wait_to_play_outro` |When set to `false`, the pattern will not wait for the `loop` source to stop before playing the `outro` source|