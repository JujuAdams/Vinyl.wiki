A **Multi** pattern will play all nested [sources](https://github.com/JujuAdams/vinyl/wiki/Source) simultaneously. This is useful for music arrangements where you might want to cross-fade individual instrument stems or for ambiences where proximity to certain features changes the emphasis of certain layers.

If `loop` is set to `true`, each **individual** [source](https://github.com/JujuAdams/vinyl/wiki/Source) will loop at their own rate. This means that each [source](https://github.com/JujuAdams/vinyl/wiki/Source) loops seamlessly but they may go out of sync (even if they have the same apparent length).

If you want to synchronize playback of all [sources](https://github.com/JujuAdams/vinyl/wiki/Source) with a multi pattern, set `synchronize` to `true`. This ensures that the pattern's behaviour will be controlled by the **shortest** [source](https://github.com/JujuAdams/vinyl/wiki/Source). If two or more [sources](https://github.com/JujuAdams/vinyl/wiki/Source) have the exact same length, then the [source](https://github.com/JujuAdams/vinyl/wiki/Source) with the lower index in `sources[]` will be chosen as the "master" [source](https://github.com/JujuAdams/vinyl/wiki/Source).

`synchronize` can also be used without `loop`. If `synchronize` is set to `true`, the multi pattern will [stop](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping) all child sources when the shortest source [stops](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping).

A multi pattern is considered ["stopping"](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping) when *all* child sources are either [stopping](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping) or [finished](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_finished). A multi pattern is considered ["finished"](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_finished) when *all* child sources have [finished](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_finished)

&nbsp;

*Properties:*

|Name                 |Intent                                                                         |
|---------------------|-------------------------------------------------------------------------------|
|[**Common**](Pattern)|[Shared properties across all patterns](Pattern)                               |
|**Specific**         |                                                                               |
|`sources[]`          |Array of [sources](https://github.com/JujuAdams/Vinyl/wiki/Source) to play simultneously                                                              |
|`synchronize`        |Whether [sources](https://github.com/JujuAdams/Vinyl/wiki/Source) should have their playback synchronized                        |
|`loop`               |Whether the pattern loops. With `synchronize` set to `true`, every [source](https://github.com/JujuAdams/Vinyl/wiki/Source) will replay at the same time. With `synchronize` set to `false` each [source](https://github.com/JujuAdams/Vinyl/wiki/Source) loops individually                                                     |