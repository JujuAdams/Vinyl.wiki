*Queue Properties:*

|Name                 |Intent                                                                                |
|---------------------|--------------------------------------------------------------------------------------|
|**Shared**           |                                                                                      |
|`buss`               |Buss for playback. If this variable isn't set, `"master"` will be used                |
|`gain`               |Base gain                                                                             |
|`gain_variance_min`  |Lower bound of gain variation (relative to `gain`)                                    |
|`gain_variance_max`  |Upper bound of gain variation (relative to `gain`)                                    |
|`pitch`              |Base pitch                                                                            |
|`pitch_variance_min` |Lower bound of pitch variation (relative to `pitch`)                                  |
|`pitch_variance_max` |Upper bound of pitch variation (relative to `pitch`)                                  |
|`time_fade_in`       |                                                                                      |
|`time_fade_out`      |                                                                                      |
|**Specific**         |                                                                                      |
|`sources[]`          |Array of sources                                                                      |
|`loop`               |Whether the template starts playing the first source in its `sources` array when the final source has finished playing|
|`pops`               |Whether the queue pops a source from its `sources` array when the source stops playing<br>*(This behaviour will force *`loop`* to *`false`*)*|
|`loop_single_source` |When set to `true`, the template will loop a source if it's the only source remaining in the `sources` array<br>*(This behaviour will force *`loop`* to *`false`* and *`pops`* to *`true`*)*|