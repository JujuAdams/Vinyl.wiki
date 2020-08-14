**Patterns** represent different kinds of logic that Vinyl can use to play sounds. Patterns are designed to be defined once at the start of the game and then reused throughout the game. There are four kinds of pattern:

1. [Loop](https://github.com/JujuAdams/vinyl/wiki/Loop-Pattern)
2. [Random](https://github.com/JujuAdams/vinyl/wiki/Random-Pattern)
3. [Queue](https://github.com/JujuAdams/vinyl/wiki/Queue-Pattern)
4. [Multi](https://github.com/JujuAdams/vinyl/wiki/Multi-Pattern)

As described on the [Source](https://github.com/JujuAdams/vinyl/wiki/Source) page, patterns can be used as sources and, as such, patterns can be nested inside other patterns. Please read the [Source](https://github.com/JujuAdams/vinyl/wiki/Source) page for more information and examples on using patterns in creative ways.

&nbsp;

All patterns contain the following basic properties, in addition to properties specific to each pattern type:

|Name                 |Intent                                                                         |
|---------------------|-------------------------------------------------------------------------------|
|`buss`               |[Buss](https://github.com/JujuAdams/vinyl/wiki/Buss) for playback<br>If this variable isn't set, then the pattern's parent's buss will be used instead. If the pattern has no parent, `"master"` buss will be used        |
|`gain`               |Base gain                                                                      |
|`gain_vary_min`  |Lower bound of gain variation (relative to `gain`)                             |
|`gain_vary_max`  |Upper bound of gain variation (relative to `gain`)                             |
|`pitch`              |Base pitch                                                                     |
|`pitch_vary_min` |Lower bound of pitch variation (relative to `pitch`)                           |
|`pitch_vary_max` |Upper bound of pitch variation (relative to `pitch`)                           |
|`time_fade_in`       |Time taken to fade the pattern in (in milliseconds)<br>Use `undefined` or a negative number for no fade in |
|`time_fade_out`      |Time taken to fade the pattern in (in milliseconds)<br>Use `undefined` or a negative number for no fade out|

&nbsp;

The global struct `vinyl_lib` exists for you to more conveniently store your patterns for access across a project. Only patterns that have been stored in `vinyl_lib` will be serialised when using [`vinyl_system_export()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_system_export).

```GML
//// Game Start
//Create a new pattern for a footstep, choosing randomly between three GameMaker audio assets
vinyl_lib.footstep = vinyl_random(snd_step_0, snd_step_1, snd_step_2);

//Set the footstep pitch to vary between 0.9 and 1.1
vinyl_lib.footstep.pitch_vary_min = -0.1;
vinyl_lib.footstep.pitch_vary_max =  0.1;

//// Step Event of a character
//If the player is holding the left or right arrow key...
if (keyboard_check(vk_left) or keyboard_check(vk_right))
{
    //And we're on the correct image for our sprite...
    if (image_index == 3)
    {
        vinyl_play(vinyl_lib.footstep); //Play a footstep sound
    }
}
```
