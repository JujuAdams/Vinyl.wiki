*Properties:*

|Name                 |Intent                                                                                |
|---------------------|--------------------------------------------------------------------------------------|
|**Common**           |                                                                                      |
|`buss`               |[Buss](https://github.com/JujuAdams/vinyl/wiki/Buss) for playback. If this variable isn't set, `"master"` will be used         |
|`gain`               |Base gain                                                                      |
|`gain_variance_min`  |Lower bound of gain variation (relative to `gain`)                             |
|`gain_variance_max`  |Upper bound of gain variation (relative to `gain`)                             |
|`pitch`              |Base pitch                                                                     |
|`pitch_variance_min` |Lower bound of pitch variation (relative to `pitch`)                           |
|`pitch_variance_max` |Upper bound of pitch variation (relative to `pitch`)                           |
|`time_fade_in`       |Time taken to fade the pattern in (in milliseconds)<br>Use `undefined` or a negative number for no fade in |
|`time_fade_out`      |Time taken to fade the pattern in (in milliseconds)<br>Use `undefined` or a negative number for no fade out|
|**Specific**         |                                                                               |
|`sources[]`          |Array of [sources](https://github.com/JujuAdams/Vinyl/wiki/Source)             |
|`playing_index`      |The index of `sources[]` that is currently playing                             |
|`loop`               |Whether the queue starts playing the first source in its `sources` array when the final source has finished playing|
|`pops`               |Whether the queue pops a source from its `sources` array when the source stops playing<br>*(This behaviour will force *`loop`* to *`false`*)*|
|`loop_last_source`  |When set to `true`, the queue will loop a source if it is the only source in the `sources` array<br>*(This behaviour will force *`loop`* to *`false`* and *`pops`* to *`true`*)*|