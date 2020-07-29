A **Random** template has no fixed number of input sources, but it must have at least one source. Sources available to sound instances created using a Random template are stored in the `sources[]` array.

The `loop` property determines whether Random sound instances will play their randomized audio indefinitely once playback has started. Gain and pitch will be re-randomized for every new source played by a Random sound instance.

&nbsp;

*Random Properties:*

|Name                 |Intent                                                                         |
|---------------------|-------------------------------------------------------------------------------|
|**Shared**           |                                                                               |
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
|`sources[]`          |Array of sources                                                               |
|`loop`               |Whether the template loops                                                     |