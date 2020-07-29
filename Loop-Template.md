A **Loop** template has three input sources: a *head*, a *loop*, and a *tail*.

When a Loop template is played using [`vinyl_play()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_play), a new [sound instance](https://github.com/JujuAdams/Vinyl/wiki/Sound-Instance) is created. The sound instance will first play the `head` source. Once the `head` source has finished playing (or if none exists) then the `loop` source will play. The `loop` source will be looped indefinitely until [`vinyl_stop()`](https://github.com/JujuAdams/Vinyl/wiki/vinyl_stop) is called targeting the sound instance. After the sound instance has been directed to stop playing, the sound instance will play the `tail` source at the end of the next loop of the `loop` source.

The following combinations of sources are valid:
1. `loop`
2. `head + loop`
3. `loop + tail`
4. `head + loop + tail`

&nbsp;

*Loop Properties:*

|Name                 |Intent                                                                         |
|---------------------|-------------------------------------------------------------------------------|
|**Common**           |                                                                               |
|`buss`               |Buss for playback. If this variable isn't set, `"master"` will be used         |
|`gain`               |Base gain                                                                      |
|`gain_variance_min`  |Lower bound of gain variation (relative to `gain`)                             |
|`gain_variance_max`  |Upper bound of gain variation (relative to `gain`)                             |
|`pitch`              |Base pitch                                                                     |
|`pitch_variance_min` |Lower bound of pitch variation (relative to `pitch`)                           |
|`pitch_variance_max` |Upper bound of pitch variation (relative to `pitch`)                           |
|`time_fade_in`       |                                                                               |
|`time_fade_out`      |                                                                               |
|**Specific**         |                                                                               |
|`head`               |Head source                                                                    |
|`loop`               |Loop source                                                                    |
|`tail`               |Tail source                                                                    |