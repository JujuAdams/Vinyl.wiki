A **Buss** is a way of organising [sound instances](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) into groups of sounds. Changing the gain of a buss will dynamically change the gain of child sound instances, and stopping a buss will stop all child sound instances.

Busses can be nested inside each other. If the parent buss has its gain increased or decreased, child busses have their gains modified multiplicatively. Stopping a buss will stop all child busses too.

A [pattern](https://github.com/JujuAdams/vinyl/wiki/Pattern) can have its `buss` property set so that any sound instances that are created using that pattern are automatically played in the given buss.

Busses are created using [`vinyl_buss_create()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_buss_create) and can be retrieved with [`vinyl_buss_get()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_buss_get). Busses are intended to be set up once at the start of the game and not deleted thereafter (though properties of busses can be changed at will). The `"master"` buss is special, it always exists, and can be accessed using the global struct `vinyl_master` or `vinyl_buss_get("master")`.

&nbsp;

All busses contain the following properties:

|Name            |Intent                                                                       |
|----------------|-----------------------------------------------------------------------------|
|`gain`               |Gain for playback                                                              |
|`gain_target`        |Target gain to interpolate towards                                             |
|`gain_rate`          |Rate of change for the above interpolation (gain units per second)             |
|`pitch`              |Pitch for playback                                                             |
|`pitch_target`       |Target pitch to interpolate towards                                            |
|`pitch_rate`         |Rate of change for the above interpolation (pitch units per second)            |
|`<childBuss1>{}`|**Read only**. A buss struct for a child buss. The name of the variable is the same as the name specified when calling [`vinyl_buss_create()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_buss_create)|
|`<childBuss2>{}`|**Read only**. A buss struct for another child buss                                         |
|...             |...                                                                          |

&nbsp;

If [`vinyl_buss_create()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_buss_create) is called in the scope of another buss struct, the new buss will be treated as a child of the scoped buss. If a buss is created outside the scope of a buss struct then the new buss will be parented to the default `"master"` buss.

```GML
with(vinyl_buss_create("sound effect")) //This buss is a child of "master"
{
    //These two buss are children of "sound effect"
    vinyl_buss_create("footsteps");
    vinyl_buss_create("narration");
}