# Boulder Dash
This game mode involves players running away from a boulder and along the way, trying to steal as much power from nearby orbs as possible.

## Setting up in Unreal
This small guide assumes you have knowledge on how to use the procedural level generator blueprint! If you do not know please refer to the BP_ProceduralLevelGenerator wiki page, or contact the programmer who made it directly for more assistance.

1. Make sure in the `World Settings` pane that `GameMode Override` reads `BP_BoulderDashGameMode`.
2. Copy and paste level blueprint nodes from the testing boulder dash map located at: `Amazeballz/Maps/Testing/Procedural/BoulderDash/` into your own boulder dash level. **This makes sure all player cameras use the same camera.**
3. Make sure you place **YOUR** boulder dash boulder reference into the level blueprint for the `Set View Target with Blend` node.
4. Place some directional lighting into your level.
5. Place `BP_ProceduralLevelGenerator` asset from `Amazeballz/Blueprints/Procedural/` into your level.
6. Make sure you have setup your chunks as instructed in the BP_ProceduralLevelGenerator wiki page.
7. Place `BP_Character` from `Amazeballz/Blueprints/Characters/` into your level.
8. Add a power component to the character in the level.
9. Set the maximum power level to the level you want players to work up to (e.g. 100).
