# Boulder Dash
This game mode involves players running away from a boulder and along the way, trying to steal as much power from nearby orbs as possible.

## Setting up in Unreal
This small guide assumes you have knowledge on how to use the procedural level generator blueprint! If you do not know please refer to the BP_ProceduralLevelGenerator wiki page, or contact the programmer who made it directly for more assistance.

1. Make sure in the `World Settings` pane that `GameMode Override` reads `BP_BoulderDashGameMode`.
2. Add a `BP_Boulder` from `Amazeballz/Blueprints/Objects/` into the level (just anywhere for now).
3. Place some directional lighting into your level.
4. Place `BP_ProceduralLevelGenerator` asset from `Amazeballz/Blueprints/Procedural/` into your level.
5. Make sure you have setup your chunks as instructed in the BP_ProceduralLevelGenerator wiki page.
6. Place `BP_PC` from `Amazeballz/Blueprints/Characters/` into your level.
7. Look at the `C_Power` component for this character.
8. Set the maximum power level to the level you want players to work up to (e.g. 100) via the `Maximum Power` field.
9. In order to place the starting point for the game, please simulate the level to see where chunks generate.
10. Select the first chunk you want to begin at and record the position of that chunk.
11. Create two or three cubes for the starting ground chunks and manually place them along the position of the initial chunk (depends on chunk size). Place them along so they fit in with the generation.
12. Simulate to see if you are positioning right (typically this goes up in 1000s, so add 1000 onto the highest value of the position for the starting chunk).
13. Place the boulder at the very beginning and set the starting force to roll in the direction of the player (~30000).
14. Then place the characters on the next chunk along.
15. Make sure you set the `Player Index` field of the player characters under `Player Properties` to the correct index values (0 for player 1, 1 for player 2 etc.).
16. Finally, make sure to set the `Auto Possess Player` field under `Pawn` in the details pane to the correct players.
17. You should be able to test the game now.
