* BUG - in game setup screen, clicking the button with the arrow pointing up does not highlight it correctly. Also these buttons do not seem to be functioning correctly.
* BUG - clicking on an empty square to place ship places ship 3 tiles lower than where clicked.
* BUG- rotating ship button doesn’t work
* BUG- Name field for highscore is only 2 char long, cant see first char after typing 3
* UNSURE - FPS printed at the bottom right looks like “FPS: (759.5,  3”, this looks incorrect.
* UNSURE - music is reasonably unsettling
* FUNCTIONAL - Classic battleship rules allow for (1) two space ship, (2) three space ships, (1) four space ship and (1) five space ship. The current implementation includes a one space ship and only (1) three space ship.
* FUNCTIONAL - Winner text only flashes onscreen for a brief moment before moving to highscore screen.

* FIXME - MenuController.vb - line 95 - for is incorrectly tabbed.

* EndingGameController.vb - magic number at line 22
* DeploymentController.vb - line 131 - obsolete if statement, with commented out code
* DeploymentController.vb - line 117 - commented out code
* DeploymentController.vb - line 146 - commented out code - do we still need obsolete non-bitmap code?
* EndingGameController.vb - line 22 - magic number
* BUG - GameController.vb - line 79 - if AIOption is not hard or medium, will default to HARD, not EASY.
* FIXME - GameLogic.vb - line 4- magic numbers
* BUG - GameResources.vb - line 43 - Siren.wav not being found - this is the line that loads that file.
* FIXME - GameResources.vb - line 116 - magic numbers
* UNSURE - GameResources.vb - line 185 + 192 - commented out code
* FIXME - GameResources.vb - magic numbers in delay times. 100, 500, 1500. ?
* FIXME - HighScoreController.vb - line 118 - incorrectly tabbed.
* FIXME - UtilityFunctions.vb - line 229 - magic numbers
* FIXME - GameController.vb - line 107 - parameter args not being used. Should be removed from function parameters. Mentioned in function's comments.
* UNSURE - UtilityFunctions - line 121 - commented out code, which will draw ships onto the grid. This either needs to be deleted or un-commented out. Perhaps it was for testing?
* FIXME - UtilityFunctions - line 211 - magic numbers on DrawFramerate. Also unsure if they are the correct magic numbers given that the display looks odd, and has an unclosed bracket.

