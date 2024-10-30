<h1>CHECKLIST:</h1>
KLART:<br>
1. Fixa tillgänglighet<br>
2. Skriva GameLogic (Implementera moveTile(), isValidMove() isPuzzleSolved(), isBottomRightTileEmpty())<br> 
3. Skriva GameBoard (Implementera lockGameState() )<br>
4. Skriva GameWindow<br>
5. Implementera show case-bräde<br>
6. utöka lockGameState();<br>
7. utöka GameWindow med: (Panel som räknar moves), Panel som visar meddelanden, ex "Grattis", Knappar som shufflar, knapp som fuskar(createShowcase())<br>
(8. lägga till .idea till gitignore??)<br>
9. Implementera logik så alla genererade pussel går att lösa<br>
10. BUG: Behöver resetta tile color ifall man shufflar efter att ha vunnit<br>
11. BUG: Behöver resetta moves ifall man shufflar<br>
12. BUG: Winmessage visar sig inte när spelet är klart<br>
<br>
TO DO:<br>

13. 4st varningar i GameLogicTest<br>
14. Features?<br>
<h1><b>RECORD: Tile</b></h1>
<b>FIELDS:</b><br>
JButton button -> 'represents a tile in the game.'<br>
<br>

<h1><b>CLASS: GameBoard</b></h1>
<b>FIELDS:</b><br>
int boardHeight, boardWidth -> 'dimensions for the board. Set by parameters of constructor.'<br><br>

Tile[][] tiles - > 'A tile object has a JPanel field and this 2d-array constitutes the game board.'<br>

GameLogic gameLogic - > 'a reference to the game board is passed to the constructor of the game logic object.'<br>
<br>
<b>METHODS:</b><br> 
JPanel <i>createGameBoard()</i> - > 'A JPanel is generated including buttons and a not enabled button representing the blank tile. Sets action listeners to corresponding tile.'<br>

Array<Integer> <i>createShuffledValues()</i> - > 'Returns a shuffled list of integers representing the tiles on the board. 0 represents the blank tile. A sublist of the values before shuffling is passed to the setSolvedOrder method in game logic to keep track of the puzzle key.'<br>

void <i>setEmptyTile()</i> - > 'Sets the text of the tile with value 0 to blank and disables the button to represent the blank tile.'<br

void <i>lockGameState()</i> - > 'Called when the puzzle is solved and disables all tiles.'<br>
<br>
<b>INNER CLASS: buttonListener implements ActionListener</b><br> 
FIELDS: int row, col - > 'keeps track of where the button is located in the grid.'<br>
METHOD: <i>actionPerformed()</i> - > 'calls performAction in game logic class and passes the row and column of the button pressed.'<br> 

<h1><b>CLASS: GameLogic</b></h1>
<b>FIELDS:</b><br>
int emptyTileCol, emptyTileRow - > 'Keeps track of the XY coordinates of the blank tile.'<br><br>

int[] solvedOrder - > 'Keeps track of the puzzle key. Example: a 2x2 puzzle will produce an array {1,2,3}.'<br>

GameBoard board - > 'A reference to the game board object and entailed tiles.'<br>
<br>
<b>METHODS:</b><br>
void <i>performAction(row, col)</i> - > 'Calls isPuzzledSolved() if the return value of isValidMove is true.'<br>

boolean <i>isValidMove(int row, int col)</i> - > 'Checks if the horizontal or vertical distance from pressed tile is within limits.'<br>

boolean <i>moveTile(int row, int col)</i> - > 'Updates coordinates from blank tile. Swaps values between empty and pressed tile if allowed by rule set.'<br>

boolean <i>isPuzzledSolved()</i> - > 'Iterates through game board tiles and checks if value pattern corresponds to solvedOrder.'<br>

boolean <i>bottomRightTileEmpty()</i> - > 'Used in isPuzzleSolved. Rule set specifies the bottom right tile has to be blank.'<br>

void <i>setEmptyTile(int x, int y)</i> - > 'Called while game board is created and in method moveTile. Updates fields representing the XY coordinates for the blank tile.'<br>

void <i>setSolvedOrder(ArrayList<Integer> solvedOrder)</i> - > 'Sets the pattern for the solved puzzle. Called while creating the gameboard.'<br>

<h1><b>CLASS: GameWindow</b></h1>
Draws the game and potentially other features such as player moves, score keeping etc.<br>

<h1><b>Resources:</b></h1>
https://www.geeksforgeeks.org/check-instance-15-puzzle-solvable/
