**These functions represent planned features for phase 2 of production.**

*Configuration*

- [`vinyl_asset_split(audioAsset, time1, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_asset_split)

*System*

- [`vinyl_system_max_gain(gain)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_system_max_gain)
- [`vinyl_system_export()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_system_export)
- [`vinyl_system_import(string)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_system_import)

*Templates*

- [`vinyl_template_blend(name, parameterName, animationCurve, source1, source2, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_blend)

*Playback*

- [`vinyl_pause(soundInstance/group, state)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_pause)
- [`vinyl_is_paused(soundInstance/group)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_paused)

*Busses*

- [`vinyl_buss_destroy(bussName)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_buss_destroy)

*Triggers*

- [`vinyl_trigger_create(source, newSourceName, time, scope, function)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_trigger_create)
- [`vinyl_trigger_create_bpm(source, newSourceName, offset, bpm, scope, function)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_trigger_create_bpm)
- [`vinyl_trigger_create_stopped(source, newSourceName, scope, function)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_trigger_create_stopped)
- [`vinyl_trigger_destroy(source)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_trigger_destroy)

*Spatial Audio*

- [`vinyl_listener_set(x, y, [z])`](https://github.com/JujuAdams/vinyl/wiki/vinyl_listener_set)
- [`vinyl_listener_get()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_listener_get)
- [`vinyl_play_on(source, emitter)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_play_on)
- [`vinyl_play_at(source, x, y, [z])`](https://github.com/JujuAdams/vinyl/wiki/vinyl_play_at)

*Parameters*

- [`vinyl_parameter_set(name, inputValue, time, [animationCurve])`](https://github.com/JujuAdams/vinyl/wiki/vinyl_parameter_set)
- [`vinyl_parameter_get(name)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_parameter_get)
- [`vinyl_parameter_get_ouput(name)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_parameter_get_ouput)

*GM Audio Group Helpers*

- [`vinyl_audio_group_flush(audioGroup, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_audio_group_flush)
- [`vinyl_audio_group_flush_all()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_audio_group_flush_all)
- [`vinyl_audio_group_fetch(audioGroup, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_audio_group_fetch)
- [`vinyl_audio_group_commit()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_audio_group_commit)
- [`vinyl_audio_group_get_progress()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_audio_group_get_progress)

|Name                 |Intent                                                                         |
|---------------------|-------------------------------------------------------------------------------|
|`spatial`            |                                                                               |
|`spatial_size`       |                                                                               |
|`spatial_attenuation`|                                                                               |
|`spatial_factor`     |                                                                               |