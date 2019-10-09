## lib (Folder)
Contains all the necessary library and dll files for the code.
## packages (Folder)
Contains additional packages for functions such as unit testing (NUnit.Framework)
## Resources (Folder)
Contains the resources for the battleship game including:
 * animations (folder)
 * bundles (folder)
 * fonts (folder)
 * images (folder)
 * panels (folder)
 * sounds (folder)
 * highscores.txt
 * SwinGame.icns
 * SwinGame.ico

These are used throughout the game for the GUI and graphics displayed to the user along with the audio effects.
## src (Folder)
This folder contains the main source code for the game. It has the following files:
 * **Model (folder) -** contains individual classes of objects used in the game such as player characters, ships, gameboard, tiles etc.
 * **DeploymentController.cs -** for controlling player actions during deployment
 * **DiscoveryController.cs -** handles menu and clicking during the main game phase 
 * **EndingGameController.cs -** manages interactions at the end of the game
 * **GameController.cs -** controls the game, manages user input and displays the game state
 * **GameLogic.cs -** main function which starts the game
 * **GameResources.cs -** loads all the necessary resources to be used in the game
 * **GameState.cs -** contains the game states
 * **HighScoreController.cs -** controls the displaying and collection of high score data
 * **MenuController.cs -** handles the graphics and interactions of the menus (main/game/settings menu)
 * **UtilityFunctions.cs -** defined methods for drawing and mouse interactions
## Other files
 * BattleShips.csproj
 * Battleships.sln 
 * Battleships.userprefs
 * bin
 * build.sh
 * clean.sh
 * contributors.txt
 * out.log
 * packages.config
 * README.md
 * run.sh


