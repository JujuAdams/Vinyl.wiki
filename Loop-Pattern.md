A **Loop** pattern has three input [sources](https://github.com/JujuAdams/Vinyl/wiki/Source): an `intro`, a `loop`, and an `outro`.

When a Loop pattern is played using [`vinyl_play()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_play), a new [sound instance](https://github.com/JujuAdams/Vinyl/wiki/Sound-Instance) is created. The sound instance will first play the `intro` source. Once the `intro` source has finished playing (or if none exists) then the `loop` source will play. The `loop` source will be played indefinitely until [`vinyl_stop()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_stop) is called targeting the sound instance. After the sound instance has been directed to stop playing, the sound instance will play the `outro` source at the end of the next loop of the `loop` source.

*N.B. The `intro` and `outro` sources will never loop*

The following combinations of sources are valid:
1. `loop`
2. `intro -> loop`
3. `loop -> outro`
4. `intro -> loop -> outro`

&nbsp;

*Properties:*

|Name                 |Intent                                                                         |
|---------------------|-------------------------------------------------------------------------------|
|**Common**           |                                                                               |
|                     |See the [Patterns](https://github.com/JujuAdams/vinyl/wiki/Pattern) page       |
|**Specific**         |                                                                               |
|`intro`              |Intro [source](https://github.com/JujuAdams/Vinyl/wiki/Source)                 |
|`loop`               |Loop [source](https://github.com/JujuAdams/Vinyl/wiki/Source)                  |
|`outro`              |Outro [source](https://github.com/JujuAdams/Vinyl/wiki/Source)                 |