A **Source** is something that Vinyl can play as a sound.

This is either:

1. a native [GameMaker audio asset](https://manual.yoyogames.com/#t=The_Asset_Editors%2FSounds.htm)
2. a Vinyl [template](https://github.com/JujuAdams/vinyl/wiki/Template)

The gain of a particular GameMaker audio asset can be adjusted across an entire project by using [`vinyl_global_asset_gain()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_global_asset_gain), otherwise using a native GameMaker audio asset is uncomplicated.

&nbsp;

Because sources can be templates and templates play sources, this means it is possible to nest a template inside a template inside a template (and so on) to combine behaviours. This is a powerful tool to achieve complex audio landscapes with a minimal amount of work.

In this example, we define a [Random](https://github.com/JujuAdams/vinyl/wiki/Random-Template) template and nest it inside a [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Template):

```GML
vinyl_template_random("random song section", snd_song_loop_0, snd_song_loop_1);
vinyl_template_loop("song", snd_song_head, "random song section", snd_song_tail);
```

If we then call [`vinyl_play("song")`](https://github.com/JujuAdams/vinyl/wiki/vinyl_play), Vinyl will create a new [sound instance](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) and play the `"song"` template. `snd_song_head` will play and, once finished, `"random song section"` will be played (either `snd_song_loop_0` or `snd_song_loop_1`). The `"random song section"` template will continue to loop forever, choosing to play either one of its two sources at the start of every loop, until [`vinyl_stop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop) is called targeting the sound instance. Once [`vinyl_stop()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_stop) is called, `snd_song_tail` will play at the end of the next loop and then the [sound instance](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) will stop playing entirely.