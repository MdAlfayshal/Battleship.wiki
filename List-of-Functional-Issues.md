# Errors

* Add NUnit Framework
* Add System.Data
* Remove static class for constructor defination
* Keycode.VK change to Keycode.vk
* gamelogic.cs,utilityfunctions.cs - using SwinGameSDK;
* case TileView.Ship has two instances --> merge them
* animationHasEnded --> AnimationHasEnded
* added DrawScreen() method
* Conversion.Int --> ((int)sn)
* change to DeploymentController.HandleDeploymentInput ();
* change to DiscoveryController.HandleDiscoveryInput ();
* change to EndingGameController.HandleEndOfGameInput ();
* change to MenuController.DrawMainMenu ();
* change to MenuController.DrawGameMenu ();
* change to MenuController.DrawSettings ();
* change to DeploymentController.DrawDeployment ();
* change to DiscoveryController.DrawDiscovery ();
* change to EndingGameController.DrawEndOfGame ();
* change to HighScoreController.DrawHighScores ();
* change _menucontroller (menu) --> [menu]
* change _Scores.Item --> _Scores[i]
* change _Music (menu), _Sounds (sound), _Fonts (font), _Images (image) --> _Music [menu], _Sounds [sound], _Fonts [font], _Images [image]

## Additional Errors Fixed

### UtilityFunctions.cs(DrawCustomField())
switch (grid.Item (row, col)) --> switch (grid[row, col]) 

### GameResources.cs(FreeFonts())
foreach (obj in _Fonts.Values) --> foreach (Font obj in _Fonts.Values) 

### GameResources.cs(FreeImages())

foreach (obj in _Images.Values) --> foreach (Bitmap obj in _Images.Values) 

### GameResources.cs(FreeSounds())
foreach (obj in _Sounds.Values) --> foreach (SoundEffect obj in _Sounds.Values) 

### GameResources.cs(FreeMusic())

foreach (obj in _Music.Values)  foreach (Music obj in _Music.Values) 

# (Add class name to methods)
### GameResources.cs
* GameResources.LoadResources() 
* GameResources.FreeResources() 
* GameResources.GameMusic() 
* GameResources.GameImage() 
* GameResources.GameFont() 
* GameResources.GameSound()

### UtilityFunctions.cs   
* UtilityFunctions.DrawMessage()  
* UtilityFunctions.IsMouseInRectangle()  
* UtilityFunctions.Message  
* UtilityFunctions.DrawField()  
* UtilityFunctions.DrawSmallField()  
* UtilityFunctions.FIELD_TOP  
* UtilityFunctions.FIELD_LEFT
* UtilityFunctions.FIELD_HEIGHT  
* UtilityFunctions.CELL_WIDTH
* UtilityFunctions.CELL_GAP 
* UtilityFunctions.AddExplosion() 
* UtilityFunctions.DrawAnimationSequence()  
* UtilityFunctions.AddSplash() 
* UtilityFunctions.UpdateAnimations() 
* UtilityFunctions.DrawBackground() 
* UtilityFunctions.DrawAnimations()

### GameController.cs 
* GameController.AddNewState() 
* GameController.HumanPlayer 
* GameController.EndDeployment() 
* GameController.Attack() 
* GameController.ComputerPlayer 
* GameController.DrawScreen() 
* GameController.HandleUserInput() 
* GameController.EndCurrentState() 
* GameController.SetDifficulty

### HighScoreController.cs
* HighScoreController.ReadHighScore()  
* HighScoreController.HandleHighScoreInput

### MenuController.cs
* MenuController.HandleMainMenuInput()  
* MenuController.HandleGameMenuInput()  
* MenuController.HandleSetupMenuInput()  
