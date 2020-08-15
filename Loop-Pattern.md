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
|[**Common**](Pattern)|[Shared properties across all patterns](Pattern)                               |
|**Specific**         |                                                                               |
|`intro`              |Intro [source](https://github.com/JujuAdams/Vinyl/wiki/Source)                 |
|`loop`               |Loop [source](https://github.com/JujuAdams/Vinyl/wiki/Source)                  |
|`outro`              |Outro [source](https://github.com/JujuAdams/Vinyl/wiki/Source)                 |
|`wait_to_play_outro` |When set to `false`, the pattern will not wait for the `loop` source to stop before playing the `outro` source|