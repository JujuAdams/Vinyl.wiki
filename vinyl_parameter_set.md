**This function represents planned features for phase 2 of production.**

`vinyl_parameter_set(name, inputValue, time, [animationCurve])`

**Returns:** N/A (`undefined`)

|Argument|Name              |Purpose                                            |
|--------|------------------|---------------------------------------------------|
|0       |`name`            |Name of the parameter to set                       |
|1       |`inputValue`      |Input value, from 0 to 1                           |
|2       |`time`            |Time to take to tween to the target input value    |
|[3]     |`[animationCurve]`|Animation curve to use to transform the input value|

The sound instance is played in the group defined by the template. If no group is defined, then the sound will be played in the `"master"` group.