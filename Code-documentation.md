## Changes of the program
* System.Data is removed for all classes in the program
* SwinGameSDK is added in GameLogic and UtilityFunction class
* Hard-coded attributes of KeyCode such as VK_UP or VK_DOWN is removed and replaced with the original attributes of the KeyCode like vk_UP or vk_DOWN.
* Conversion.Int is replaced with Convert.ToInt32 in DeploymentController class.
* Switch case statement is replaced with if else statement in UtilityFunction class.
* The TileView this methods which uses in UtiltyFunctions is replaced with TileView Item methods.
* Most of the methods which are implemented in its own classes and called in different classes is added with its own classes.
* Add the "UtilityFunctions.FIELD_TOP" for the row in the DoDeployClick() method of DeploymentController class.
* Add a new class which is called "AIEasyPlayer" for the Easy Mode of AI in the Battleship game.