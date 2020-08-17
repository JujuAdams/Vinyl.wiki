A **Loop** pattern has three input [sources](Source): an `intro`, a `loop`, and an `outro`.

When a Loop pattern is played using [`vinyl_play()`](Functions-(Playback)#vinyl_playsource), a new [sound instance](Sound-Instance) is created. The sound instance will first play the `intro` source. Once the `intro` source has finished playing (or if none exists) then the `loop` source will play. The `loop` source will be played indefinitely until [`vinyl_stop()`](Functions-(Playback)#vinyl_stopsoundinstancebuss) is called targeting the sound instance. After the sound instance has been directed to stop playing, the sound instance will play the `outro` source at the end of the next loop of the `loop` source.

*N.B. The `intro` and `outro` [sources](Source) should never be set to loop otherwise this pattern will fail to execute properly.*

The following combinations of [sources](Source) are valid:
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
|`intro`              |Intro [source](Source)                                                         |
|`loop`               |Loop [source](Source)                                                          |
|`outro`              |Outro [source](Source)                                                         |
|`wait_to_play_outro` |When set to `false`, the pattern will not wait for the `loop` source to stop before playing the `outro` source|