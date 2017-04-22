# BP_ProceduralLevelGenerator

### Exposed Variables
| Name | Type | Description |
| --- | --- | --- |
| Chunk Names | String Array | Names of the chunks that should be used to randomly generate this level. |
| Chunk Size X | Float | How wide can chunks be? |
| Chunk Size Y | Float | How long can chunks be? |
| Random Rotation | Bool | Should each chunk randomly rotate itself? |
| Map Size X | Int | How many chunks along the x axis? |
| Map Size Y | Int | How many chunks along the y axis? |

### What does it do?
This is a tool that will allow designers and artists to create chunks for levels, these chunks will then be streamed into the level using random generation.

This will randomly select chunks to generate from the chunk names array, and then place them into the level based on map and chunk size. Each chunk is also randomly rotated, but this will be controlled more in future updates.

Summary:

* Randomly generate a level based on a specified map size (doesn't have to be in a grid format).
* Allow designers and artists to produce chunks that may be generated in the level.

### Using in Unreal
This section will talk through how to add this procedural level generator to a new empty map in unreal.

1. Drag and drop `BP_ProceduralLevelGenerator` into your level.
2. Add some directional lighting to the map.

### Setting up Chunks
1. Open the `Levels` window, if this is not already open, you can find it under `Windows/Levels`.
2. In the levels window, select `Persistent Level` by double clicking on it.
3. Click the `Levels` drop down box just above and select `Create New...`.
4. Select the place you would like to save this chunk (same place as the map will do fine), as well as the name of this chunk.
5. You should see your new chunk appear **underneath** `Persistent Level` in the levels window, double click your new chunk.
6. Now click back to the world outliner, and add a 10 x 10 cube at the **origin**.  
**NOTE: make sure all chunks are within the same size (in this case within a 10 x 10 scale) and are located at the origin.**
7. Now hide the chunk you just created by clicking the eye icon to the left of the chunk name in the `Levels` window.
8. Now repeat these steps to add new chunks to the level.

### Using the Chunks
1. Once you are happy with the chunks you have, double click on `Persistent Level` in the `Levels` window.
2. Make sure all of the chunks you have created are **hidden** as described above in Setting up Chunks.
3. Go to the `World Outliner`.
4. Select `BP_ProceduralLevelGenerator`.
5. In the details pane, set the `Chunk Size X` and `Chunk Size Y` to the **MAXIMUM** size **ALL** chunks can go up to, e.g. 10 x 10.
6. Toggle random rotation on/off using `Random Rotation`.
7. Add elements to the `Chunk Names` array for the amount of chunks you want to use for this map.
8. Type in your chunk names for each element, i.e. if a chunk name is "MP_TP01" type in **just** "MP_TP01".
9. Under map properties set the `Map Size X` and `Map Size Y` variables to the size of the map you want to generate.
10. Hit simulate to test if you chunks generate.

### Future Updates
* A* Algorithm - This will make sure that players are actually able to complete the levels generated.
* Starting Chunk Support - This will provide a way to allow designers to specify certain chunks that should always appear in a specific spot (i.e. at the start of the map).

### Credits
Pub Games for the YouTube tutorial on generation using streaming levels - https://www.youtube.com/watch?v=VmRggTwhiew&t=608s