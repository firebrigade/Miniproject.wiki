The main class of the game is named SimpleSlickGame. This is the class where the game's main variables and objects are initialized (in the init method) and the update, render and main methods are also located here. Besides these, the class also contains some custom methods that are necessary for the game mechanics.

Basic idea:

Both the tetris level and the block can be defined as 2D matrices, that can be represented by jagged arrays. To make the game work, several functions will adjust the block(mainly inside the block class) and the main matrix(inside this class).

Init method:

It starts the timer of the game and the key time too, so the user is protected from holding the key for too long and triggering the same action multiple times. It also randomizes the next block that will be spawned.

Update method:

The update method organizes the flow of the game. First, it sets the difficulty, then it checks if any of the menu points are being selected. Afterwards, it will look for key input (this key input will only work inside the game, the key input for the menu is stored in the button and menu class). There are five input keys: Space-Rotation, Left-Move left/force left, Right-Move right/force right, Down-Drop the block, Escape-Exit to the pause menu. Each key condition uses the key timer.
When the update function is done with checking the input, it will proceed with checking if any lines are full or if the game is over. These are both done by custom methods that will be explained later on. 
The last part of the update method will check if the block has reached the lowest point that it can reach. If this condition is true, then it will spawn a new block, and if it's false, then it will move the block down.

Render method:

The render function is responsible, for creating the graphics and the visual interface of the game. There are two main stages of the graphics: the game and the menu. The game has an orange background, the block and leftovers and the GUI panel, that will indicate the user's points and the type of the next block. Displaying the level and the next block consists of placing rectangles on the screen using a double for loop (for x and y coordinates). The menu graphics will draw the menu class' visual appearance (set in the menu class) and also deal with updating the menu. Besides this, it will display the text "GAME OVER" if the user lost the level.

Main method:
This will create the game container frame, set the size of it and start the game. 

Custom methods:

checkLine - Checks if the the object has enough space to move one row down.

checkLeft - Checks if the block can be moved left in the level. It also works for the force functions, when the shape is only moved inside it's own matrix.

checkRight - The same as the checkLeft function just for the opposite direction.

checkFinishedLine - It will go through the whole level checking if any of the lines are full. 

checkGameOver- This function will check if the user has reached to the top, and return a true or false value.

lift - Removes the current block from the level (used if any modifications, eg. move or rotate functions are done for the block's matrix)

push - Merges the block's matrix with the main matrix
