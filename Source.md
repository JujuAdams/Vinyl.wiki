A **Source** is something that Vinyl can play as a sound.

This is either:

1. a native [GameMaker audio asset](https://manual.yoyogames.com/#t=The_Asset_Editors%2FSounds.htm)
2. a Vinyl [pattern](https://github.com/JujuAdams/vinyl/wiki/Pattern)

The gain of a particular GameMaker audio asset can be adjusted across an entire project by using [`vinyl_global_asset_gain()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_global_asset_gain), otherwise using a native GameMaker audio asset will just play the sound.

&nbsp;

Because sources can be patterns and patterns contain sources, this means it is possible to nest a pattern inside a pattern (and so on) to combine behaviours. This is a powerful tool to achieve complex audio landscapes with a minimal amount of work.

In this example, we define a [Random](https://github.com/JujuAdams/vinyl/wiki/Random-Pattern) pattern and nest it inside a [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern):

```GML
vinyl_lib.random_section = vinyl_random(snd_song_loop_0, snd_song_loop_1);
vinyl_lib.song = vinyl_loop(snd_song_intro, vinyl_lib.random_section, snd_song_outro);
```

If we then call [`vinyl_play(vinyl_lib.song)`](https://github.com/JujuAdams/vinyl/wiki/vinyl_play), Vinyl will create a new [sound instance](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) and play the `vinyl_lib.song` pattern. `snd_song_intro` will play and, once finished, `vinyl_lib.random_section` will be played, which in turn will play either `snd_song_loop_0` or `snd_song_loop_1`. `vinyl_lib.random_section` will continue to loop forever, choosing to play either one of its two sources at the start of every loop, until [`vinyl_stop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop) is called targeting the sound instance. The sound instance is now considered ["stopping"](https://github.com/JujuAdams/vinyl/wiki/vinyl_is_stopping) and `snd_song_outro` will then play once at the end of the next loop of `vinyl_lib.random_section`. When `snd_song_outro` finishes playing then the sound instance is considered ["finished"](https://github.com/JujuAdams/Vinyl/wiki/vinyl_is_finished).

It isn't necessary to store all patterns in `vinyl_lib`, especially if they're only used once, so the following code will achieve the same effect:

```GML
vinyl_lib.song = vinyl_loop(snd_song_intro, vinyl_random(snd_song_loop_0, snd_song_loop_1), snd_song_outro);
```