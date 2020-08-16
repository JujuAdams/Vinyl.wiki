### `vinyl_buss_create(bussName)`

**Returns:** [Buss](https://github.com/JujuAdams/vinyl/wiki/Buss) struct

|Argument|Name      |Purpose                                 |
|--------|----------|----------------------------------------|
|0       |`bussName`|Globally unique name to give to the buss|

If this function is called in the scope of another buss struct, the new buss will be treated as a child of the scoped buss. If a buss is created outside the scope of a buss struct then the new buss will be parented to the default `"master"` buss.

```GML
with(vinyl_buss_create("sound effect")) //This buss is a child of "master"
{
    //These two buss are children of "sound effect"
    vinyl_buss_create("footsteps");
    vinyl_buss_create("narration");
}
```

The following buss names are forbidden: `master` `gain` `gain_target` `gain_rate` `pitch` `pitch_target` `pitch_rate` `__gain` `__pitch` `__old_gain` `__old_pitch`

&nbsp;

&nbsp;

### `vinyl_buss_get(bussName)`

**Returns:** [Buss](https://github.com/JujuAdams/vinyl/wiki/Buss) struct

|Argument|Name      |Purpose                 |
|--------|----------|------------------------|
|0       |`bussName`|Name of the buss to find|