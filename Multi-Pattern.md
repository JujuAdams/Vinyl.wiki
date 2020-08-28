A **Multi** pattern will play all nested [sources](Source) simultaneously. This is useful for music arrangements where you might want to cross-fade individual instrument stems or for ambiences where proximity to certain features changes the emphasis of certain layers.

If `loop` is set to `true`, each **individual** [source](Source) will loop at their own rate. This means that each [source](Source) loops seamlessly but they may go out of sync (even if they have the same apparent length).

If you want to synchronize playback of all [sources](Source) with a multi pattern, set `synchronize` to `true`. This ensures that the pattern's behaviour will be controlled by the **shortest** [source](Source).

`synchronize` can also be used without `loop`. If `synchronize` is set to `true`, the multi pattern will [stop](Functions-(Playback)#vinyl_is_stoppingsoundinstancebuss) all child sources when the shortest source [stops](Functions-(Playback)#vinyl_is_stoppingsoundinstancebuss).

A multi pattern is considered ["stopping"](Functions-(Playback)#vinyl_is_stoppingsoundinstancebuss) when *at least* one child source is [stopping](Functions-(Playback)#vinyl_is_stoppingsoundinstancebuss) and *all* child sources are either [stopping](Functions-(Playback)#vinyl_is_stoppingsoundinstancebuss) or [finished](Functions-(Playback)#vinyl_is_finishedsoundinstancebuss). A multi pattern is considered ["finished"](Functions-(Playback)#vinyl_is_finishedsoundinstancebuss) when *all* child sources have [finished](Functions-(Playback)#vinyl_is_finishedsoundinstancebuss).

&nbsp;

*Properties:*

|Name                 |Intent                                                                         |
|---------------------|-------------------------------------------------------------------------------|
|[**Common**](Pattern)|[Shared properties across all patterns](Pattern)                               |
|**Specific**         |                                                                               |
|`sources[]`          |Array of [sources](Source)             |
|`synchronize`        |Whether [sources](Source) should have their playback synchronized                        |
|`loop`               |Whether the pattern loops. With `synchronize` set to `true`, every [source](Source) will replay at the same time. With `synchronize` set to `false` each [source](Source) loops individually                                                     |