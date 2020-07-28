`vinyl_group_create(groupName)`

**Returns:** [Group](https://github.com/JujuAdams/vinyl/wiki/Group) struct

|Argument|Name       |Purpose                                  |
|--------|-----------|-----------------------------------------|
|0       |`groupName`|Globally unique name to give to the group|

If a group is created in the scope of another group, the new group will be treated as a child of the scoped group. If a group is created outside the scope of a group then the new group will be parented to the default `"master"` group.

```GML
with(vinyl_group_create("sound effect")) //This group is a child of "master"
{
    //These two groups are children of "sound effect"
    vinyl_group_create("footsteps");
    vinyl_group_create("narration");
}
```