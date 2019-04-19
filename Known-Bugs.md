* 1 - BUG - in game setup screen, clicking the button with the arrow pointing up does not highlight it correctly. Also these buttons do not seem to be functioning correctly.
* 2 - BUG - clicking on an empty square to place ship places ship 3 tiles lower than where clicked.
* 3 - BUG- rotating ship button doesn’t work
* 4 - BUG- Name field for highscore is only 2 char long, cant see first char after typing 3
* 5 - UNSURE - FPS printed at the bottom right looks like “FPS: (759.5,  3”, this looks incorrect.
* 6 - FUNCTIONAL - Classic battleship rules allow for (1) two space ship, (2) three space ships, (1) four space ship and (1) five space ship. The current implementation includes a one space ship and only (1) three space ship.
* 7 - FUNCTIONAL - Winner text only flashes onscreen for a brief moment before moving to highscore screen.

* 8 - FIXME - MenuController.vb - line 95 - for is incorrectly tabbed.

* 9 - EndingGameController.vb - magic number at line 22
* 10 - DeploymentController.vb - line 131 - obsolete if statement, with commented out code
* 11 - DeploymentController.vb - line 117 - commented out code
* 12 - DeploymentController.vb - line 146 - commented out code - do we still need obsolete non-bitmap code?
* 13 - EndingGameController.cs - Unused references and bad variable name
* 14 - BUG - GameController.vb - line 79 - if AIOption is not hard or medium, will default to HARD, not EASY.
* 15 - FIXME - GameLogic.vb - line 4- magic numbers
* 16 - BUG - GameResources.vb - line 43 - Siren.wav not being found - this is the line that loads that file.
* 17 - FIXME - GameResources.vb - line 116 - magic numbers
* 18 - UNSURE - GameResources.vb - line 185 + 192 - commented out code
* 19 - FIXME - GameResources.vb - magic numbers in delay times. 100, 500, 1500. ?
* 20 - FIXME - HighScoreController.vb - line 118 - incorrectly tabbed.
* 21 - FIXME - UtilityFunctions.vb - line 229 - magic numbers
* 22 - FIXME - GameController.vb - line 107 - parameter args not being used. Should be removed from function parameters. Mentioned in function's comments.
* 23 - UNSURE - UtilityFunctions - line 121 - commented out code, which will draw ships onto the grid. This either needs to be deleted or un-commented out. Perhaps it was for testing?
* 24 - FIXME - UtilityFunctions - line 211 - magic numbers on DrawFramerate. Also unsure if they are the correct magic numbers given that the display looks odd, and has an unclosed bracket.
* 25 - Bug - Small ship position doesn't save
* 26 - NotABug - random button looks like it should exist but isn't drawn. (random button was what we thought was the rotate button. There is no bug here)
* 26 Bug - If you fire at a grid place that you have already fired at, the game stops you from shooting and say "you have already attacked [coordinates]!", but the "shots" counter keeps going up.
* 27 -  Add Easy AI player to resolved Game Controller Issue