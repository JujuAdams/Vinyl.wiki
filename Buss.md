A **Buss** is a way of organising [sound instances](https://github.com/JujuAdams/vinyl/wiki/Sound-Instance) such that their playback behaviour can be controlled. Changing the gain of a buss will dynamically change the gain of child sound instances.

Busses can be nested inside each other. If the parent buss has its gain increased or decreased, child busses have their gains modified multiplicatively.

A [templates](https://github.com/JujuAdams/vinyl/wiki/Template) can have its `buss` property set so that any sound instances that are created using that template are automatically played in a specific buss.

&nbsp;

*Buss Properties:*

|Name            |Intent                                                                       |
|----------------|-----------------------------------------------------------------------------|
|`gain`          |The multiplicative gain value applied to all child sound instances and busses|
|`<childBuss1>{}`|                                                                             |
|`<childBuss2>{}`|                                                                             |
|...             |...                                                                          |