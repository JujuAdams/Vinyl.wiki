### Core Scripts

*Configuration and Setup*

- [`__vinyl_macros()`](https://github.com/JujuAdams/vinyl/wiki/__vinyl_macros)

*System*

- [`vinyl_group(groupName)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_group)
- [`vinyl_tick()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_tick)

*Asset Modification*

- [`vinyl_asset_gain(audioAsset, gain)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_asset_gain)
- [`vinyl_asset_split(audioAsset, time1, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_asset_split)
- [`vinyl_asset_trigger_create(source, newSourceName, time, scope, function)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_asset_trigger_create)
- [`vinyl_asset_trigger_destroy(source)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_asset_trigger_destroy)

*Templates*

- [`vinyl_template_choice(name, source, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_choice)
- [`vinyl_template_loop(name, loop)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_loop)
- [`vinyl_template_loop_ext(name, head, loop, tail)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_loop_ext)
- [`vinyl_template_multi(name, source, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_multi)
- [`vinyl_template_blend(name, parameterName, animationCurve, source1, source2, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_blend)

*Playback*

- [`vinyl_play(source)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_play)
- [`vinyl_jump(soundInstance, nextSource)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_jump)
- [`vinyl_is_playing(soundInstance)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_playing)
- [`vinyl_position(soundInstance)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_position)
- [`vinyl_stop(soundInstance)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop)
- [`vinyl_stop_group(groupName)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop_group)
- [`vinyl_stop_all(groupName)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop_all)

*Spatial Audio*

- [`vinyl_listener_set(x, y, [z])`](https://github.com/JujuAdams/vinyl/wiki/vinyl_listener_set)
- [`vinyl_listener_get()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_listener_get)
- [`vinyl_play_on(source, emitter)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_play_on)
- [`vinyl_play_at(source, x, y, [z])`](https://github.com/JujuAdams/vinyl/wiki/vinyl_play_at)

*Parameters*

- [`vinyl_parameter_set(name, inputValue, time, [animationCurve])`](https://github.com/JujuAdams/vinyl/wiki/vinyl_parameter_set)
- [`vinyl_parameter_get(name)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_parameter_get)
- [`vinyl_parameter_get_ouput(name)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_parameter_get_ouput)

*Audio Group Helpers*

- [`vinyl_audio_group_flush(audioGroup, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_audio_group_flush)
- [`vinyl_audio_group_flush_all()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_audio_group_flush_all)
- [`vinyl_audio_group_fetch(audioGroup, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_audio_group_fetch)
- [`vinyl_audio_group_commit()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_audio_group_commit)
- [`vinyl_audio_group_get_progress()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_audio_group_get_progress)