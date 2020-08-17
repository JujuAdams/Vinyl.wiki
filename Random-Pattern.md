A **Random** pattern has a flexible number of input [sources](Source), but it must have at least one. Every time a random pattern is played, a random [source](Source) is chosen and is played.

The `loop` property determines whether a Random pattern will play their randomized audio indefinitely once playback has started. Gain and pitch will be re-randomized for every new [source](Source) played.

&nbsp;

*Properties:*

|Name                 |Intent                                                                         |
|---------------------|-------------------------------------------------------------------------------|
|[**Common**](Pattern)|[Shared properties across all patterns](Pattern)                               |
|**Specific**         |                                                                               |
|`sources[]`          |Array of [sources](Source)             |