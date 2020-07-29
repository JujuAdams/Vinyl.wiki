**This template represents planned features for phase 2 of production.**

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
|`animation_curve`    |Animation curve that governs the template                                      |
|`synchronize`        |                                                                               |