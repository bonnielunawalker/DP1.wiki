###All Files

- build.sh, compiles the code
- run.sh, runs the code and launches the program

####src File .VB

- DeploymentController, controls the players actions during the deployment phase. Allowing them to position their battleships.
- DiscoveryController, handles the input during battle phase.
- EndingGameController, responsible for managing the interactions at the end of the game.
- GameController, responsible for controlling the game, managing user input and displaying the current state of the game.
- GameLogic, opens graphics window and plays SwinGame graphics/music.
- GameResources, stores all the games media resources.
- GameState, represents the state of the battleships game play. Controls the actions and view displayed to the player.
- HighScoreController, controls displaying and collecting high score data.
- MenuController, handles drawing and user interaction from the menu's in game.  
- UtilityFunctions, methods for drawing and interacting with the mouse.

#####Model File .VB

- AIHardPlayer, AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.
- AIMediumPlayer, The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship
- AIOption, option for different AI difficulty.
- AIPlayer, The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
- AttackResult, gives the result after a shot has been made.
- BattleShipsGame, adds two players to the game, ensures all ships are deployed before starting the game, allows players to shoot, swaps turns between each player and check if battleships are destroyed.
- Direction, direction a ship can be oriented.
- ISeaGrid, defines the readonly interface of the grid, allowing each player to see and attack the oppenents grid.
- Player, see what ships are deployed or destroyed and allows players to attack.
- ResultOfAttack, result of an attack. Either hit or miss.
- SeaGrid, the grid on which ships are deployed.
- SeaGridAdapter, changes the sea grid view to a hit or a miss after an attack.
- Ship, shipnames, size, number of hits taken and location.
- Shipname, name of the ships.
- Tile, knows its location on the grid and whether its been hit before.
- TileView, values that are visable for a given title

####Resources file

- animations, folder containing all animations.
- bundles, loads various resources.
- fonts, all fonts in the program.
- images, all stills and images in the program.
- panels, the panelling and grid images.
- sounds, sound effects and music throughout the program.
- highscores, list of the highest game scores.
