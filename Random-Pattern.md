A **Random** pattern has a flexible number of input [sources](https://github.com/JujuAdams/Vinyl/wiki/Source), but it must have at least one [source](https://github.com/JujuAdams/Vinyl/wiki/Source). Every time a random pattern is played, a random [source](https://github.com/JujuAdams/Vinyl/wiki/Source) is chosen from `sources[]` and is played.

The `loop` property determines whether a Random pattern will play their randomized audio indefinitely once playback has started. Gain and pitch will be re-randomized for every new source played.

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
|`sources[]`          |Array of [sources](https://github.com/JujuAdams/Vinyl/wiki/Source) to choose from           |
|`loop`               |Whether the pattern loops                                                      |