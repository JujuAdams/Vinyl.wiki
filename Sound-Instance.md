A **Sound Instance** is a struct that Vinyl creates to keep track of what audio is playing, and what rules that audio playback should follow.

&nbsp;

*Properties:*

|Name                 |Intent                                                                         |
|---------------------|-------------------------------------------------------------------------------|
|`buss_name`          |Name of the [buss](https://github.com/JujuAdams/vinyl/wiki/Buss) being used to play this sound instance                        |
|`gain`               |Gain for playback                                                              |
|`gain_target`        |Target gain to interpolate towards                                             |
|`gain_rate`          |Rate of change for the above interpolation (gain units per second)             |
|`pitch`              |Pitch for playback                                                             |
|`pitch_target`       |Target pitch to interpolate towards                                            |
|`pitch_rate`         |Rate of change for the above interpolation (pitch units per second)            |
|`time_fade_in`       |Time taken to fade the pattern in (in milliseconds)<br>Use `undefined` or a negative number for no fade in  |
|`time_fade_out`      |Time taken to fade the pattern out (in milliseconds)<br>Use `undefined` or a negative number for no fade out|