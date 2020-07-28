### Core Scripts

*Configuration*

- [`__vinyl_macros()`](https://github.com/JujuAdams/vinyl/wiki/__vinyl_macros)
- [`vinyl_asset_gain(audioAsset, gain)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_asset_gain)
- [`vinyl_asset_split(audioAsset, time1, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_asset_split)

*System*

- [`vinyl_system_tick()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_system_tick)
- [`vinyl_system_export()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_system_export)
- [`vinyl_system_import(string)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_system_import)

*Templates*

- [`vinyl_template_loop(name, loop)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_loop)
- [`vinyl_template_loop_ext(name, head, loop, tail)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_loop_ext)
- [`vinyl_template_choice(name, source, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_choice)
- [`vinyl_template_queue(name, source, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_queue)
- [`vinyl_template_multi(name, source, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_multi)
- [`vinyl_template_blend(name, parameterName, animationCurve, source1, source2, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_template_blend)

*Queue Management*

- [`vinyl_queue_push(name, source, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_queue_push)
- [`vinyl_queue_pop(name, [count])`](https://github.com/JujuAdams/vinyl/wiki/vinyl_queue_pop)
- [`vinyl_queue_insert(name, index, source, ...)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_queue_insert)
- [`vinyl_queue_delete(name, index)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_queue_delete)
- [`vinyl_queue_get_last(name)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_queue_get_last)

*Playback*

- [`vinyl_play(source)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_play)
- [`vinyl_stop(soundInstance/group)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop)
- [`vinyl_stop_all()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop_all)
- [`vinyl_has_stopped(soundInstance/group)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_has_stopped)
- [`vinyl_position_get(soundInstance)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_position)
- [`vinyl_pause(soundInstance/group, state)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_pause)
- [`vinyl_is_paused(soundInstance/group)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_paused)
- [`vinyl_jump(soundInstance, nextSource)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_jump)

*Groups*

- [`vinyl_group_create(groupName)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_group_create)
- [`vinyl_group_destroy(groupName)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_group_destroy)

*Triggers*

- [`vinyl_trigger_create(source, newSourceName, time, scope, function)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_asset_trigger_create)
- [`vinyl_trigger_create_bpm(source, newSourceName, offset, bpm, scope, function)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_asset_trigger_create)
- [`vinyl_trigger_destroy(source)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_asset_trigger_destroy)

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