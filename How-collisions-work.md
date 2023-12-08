### Function Name: isColliding

#### Description:
[Provide a brief overview of the function, explaining its purpose and functionality.]
This function aims to see if there is a collision with a wall in front of Pac-Man, in the case where there is a collision then Pac-Man stop.
It basically calculate the 4 corners of the tile where Pac-Man is before putting the coordinates of the first corner in an other variable (here checkedCornerX and checkedCornerY). The function then call for isWall which call for a subfunction named getTileAbsPos. It finds the Y position by : 
- change the Y position in pixels by a Y position in tiles by dividing by 8 (width of a tile in pixel)(here we use shr 3)
- count how many tiles there is in the previous lines (multiplicate by the width of the screen in tiles)
- store it in tileAbsPos
- change the X position in pixels by a X position in tiles by dividing by 8 (width of a tile in pixel)(here we use shr 3)
- adding the X position to tileAbsPos to have the exact offset (Y*WIDTH+X)

Next isWall read the table at the exact offset then it compares the value obtained with all the wall's sprites predefined (here 0x01 to 0x0C). If a comparaison is true it turn the variable iscollid to 1 and jump to a private label in the main function called stopPacMan who set the velocity of Pac-Man at 0 in X and Y. 
Else the program return nothing and start again but with the second corner and so on.
If none of the four corners return isCollid then PacMan can move.

#### Parameters:
- [List and describe each parameter the function accepts. Include data types, constraints, and any other relevant information.]

#### Return Type:
[Specify the data type that the function returns. If the function doesn't return a value, mention it explicitly.]

#### Usage Example:
```[Specify the programming language, e.g., C++]
// Provide a code snippet demonstrating how to use the function with sample inputs.
```

#### Important Notes:
- [Include any crucial details or considerations that developers should be aware of when using or modifying this function.]

#### Modifications History:
- [Log any changes made to the function, including dates, reasons for modification, and the developer responsible.]

#### Test Cases:
- [List test cases to ensure the function behaves as expected under various scenarios.]

#### Additional Documentation:
- [Include links to any related documents, diagrams, or external references that aid in understanding or modifying the function.]

#### Author:
[Specify the name of the developer or team responsible for this function.]

---

**Note:** Please ensure that this documentation is kept up-to-date with any changes made to the function. It serves as a valuable resource for developers working on the project.