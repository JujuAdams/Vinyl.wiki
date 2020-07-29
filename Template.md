**Templates** are the way Vinyl compartmentalizes playback logic. Templates exist globally and are intended to be defined once at the start of the game and reused throughout the life of the application.

There are four kinds of template:

1. [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Template)

2. [Random](https://github.com/JujuAdams/vinyl/wiki/Random-Template)

3. [Queue](https://github.com/JujuAdams/vinyl/wiki/Queue-Template)

4. [Multi](https://github.com/JujuAdams/vinyl/wiki/Multi-Template)

&nbsp;

*All templates contain the following properties:*

|Name                 |Intent                                                                         |
|---------------------|-------------------------------------------------------------------------------|
|`buss`               |Buss for playback. If this variable isn't set, `"master"` will be used         |
|`gain`               |Base gain                                                                      |
|`gain_variance_min`  |Lower bound of gain variation (relative to `gain`)                             |
|`gain_variance_max`  |Upper bound of gain variation (relative to `gain`)                             |
|`pitch`              |Base pitch                                                                     |
|`pitch_variance_min` |Lower bound of pitch variation (relative to `pitch`)                           |
|`pitch_variance_max` |Upper bound of pitch variation (relative to `pitch`)                           |
|`time_fade_in`       |                                                                               |
|`time_fade_out`      |                                                                               |