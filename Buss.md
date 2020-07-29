A **Buss** is a way of organising [sound instances](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) such that their playback behaviour can be controlled. Changing the gain of a buss will dynamically change the gain of child sound instances.

Busses can be nested inside each other. If the parent buss has its gain increased or decreased, child busses have their gains modified multiplicatively.

A [templates](https://github.com/JujuAdams/vinyl/wiki/Template) can have its `buss` property set so that any sound instances that are created using that template are automatically played in a specific buss.

Busses are created using [`vinyl_buss_create()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_buss_create) and can be retrieved with [`vinyl_buss_get()`](https://github.com/JujuAdams/vinyl/wiki/vinyl_buss_get). Busses are intended to be set up once at the start of the game and not deleted thereafter. The `"master"` buss is a special case and always exists.

&nbsp;

*Buss Properties:*

|Name            |Intent                                                                       |
|----------------|-----------------------------------------------------------------------------|
|`gain`          |The multiplicative gain value applied to all child sound instances and busses|
|`<childBuss1>{}`|                                                                             |
|`<childBuss2>{}`|                                                                             |
|...             |...                                                                          |