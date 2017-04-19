# BP_ProceduralLevelGenerator

### Exposed Variables
| Name | Type | Description |
| --- | --- | --- |
| Chunk Names | String Array | Names of the chunks that should be used to randomly generate this level. |
| Starting Chunks | String Array | Names of the chunks that should always appear at the start of this level. |
| Chunk Size X | Float | How wide can chunks be? |
| Chunk Size Y | Float | How long can chunks be? |
| Map Size X | Int | How many chunks along the x axis? |
| Map Size Y | Int | How many chunks along the y axis? |

### What does it do?
This is a tool that will allow designers and artists to create chunks for levels, these chunks will then be streamed into the level using random generation.

This will randomly select chunks to generate from the chunk names array, and then place them into the level based on map and chunk size. Each chunk is also randomly rotated, but this will be controlled more in future updates.

Summary:

* Randomly generate a level based on a specified map size (doesn't have to be in a grid format).
* Allow designers and artists to produce chunks that may be generated in the level.

### Future Updates
* A* Algorithm - This will make sure that players are actually able to complete the levels generated.
* Starting Chunk Support - This will provide a way to allow designers to specify certain chunks that should always appear in a specific spot (i.e. at the start of the map).

### Credits
Pub Games for the YouTube tutorial on generation using streaming levels - https://www.youtube.com/watch?v=VmRggTwhiew&t=608s