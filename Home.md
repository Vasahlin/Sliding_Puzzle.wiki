<h1>CHECKLIST:</h1>
1. Öppna ett repo KLART<br>
2. Fixa tillgänglighet KLART<br>
3. Skriva GameBoard<br>
4. Skriva GameLogic<br> 
5. Skriva GameWindow<br>
6. Features?<br>

<h1><b>CLASS: Tile</b></h1>
<b>FIELDS:</b><br>
JButton button -> represents a tile in the game.<br>
<br>
<b>METHOD:</b><br>
Getter<br>

<h1><b>CLASS: GameBoard</b></h1>
<b>FIELDS:</b><br>
int boardHeight, boardWidth -> dimensions for the board. Set by parameters of constructor.<br>
Tile[][] tiles - > A tile object has a JPanel field and this 2d-array constitutes the game board.<br>
GameLogic gameLogic - > a reference to the game board is passed to the constructor of the game logic object.<br>
<br>
<b>METHODS:</b><br> 
createGameBoard() - > Returns a JPanel including buttons and a not enabled button representing the blank tile. Sets action listeners to corresponding tile.<br>
generateShuffledValues() - > Returns a shuffled list of integers representing the tiles on the board. 0 represents the blank tile. A sublist of the values before shuffling is passed to the setSolvedOrder method in game logic to keep track of the puzzle key.<br>
setEmptyTile() - > Sets the text of the tile with value 0 to blank and disables the button to represent the blank tile.<br>
lockGameState() - > Called when the puzzle is solved and disables all tiles.<br>
<br>


<h1><b>CLASS: GameLogic</b></h1>
<b>FIELDS:</b><br>
int emptyTileCol, emptyTileRow - > Keeps track of the XY coordinates of the blank tile<br>
int[] solvedOrder - > Keeps track of the puzzle key. Example: a 2x2 puzzle will produce a array {1,2,3}<br>
GameBoard board - > a reference to the game board object and entailed tiles<br>
<br>
<b>METHODS:</b><br>
isValidMove(int row, int col) - > Checks if the horizontal or vertical distance from pressed tile is within limits.<br>
moveTile(int row, int col) - > Updates coordinates from blank tile. Swaps values between empty and pressed tile if allowed by rule set.<br>
isPuzzledSolved() - > Iterates through game board tiles and checks if value pattern corresponds to solvedOrder.<br>
bottomRightTileEmpty() - > used in isPuzzleSolved. Rule set specifies the bottom right tile has to be blank.<br>
setEmptyTile(int x, int y) - > called while game board is created and in method moveTile. Updates fields representing the XY coordinates for the blank tile.<br>
setSolvedOrder(ArrayList<Integer> solvedOrder) - > sets the pattern for the solved puzzle. Called while creating the gameboard.<br>

<h1><b>CLASS: GameWindow</b></h1>
Draws the game and potentially other features such as player moves, score keeping etc.

<h1><b>Resources:</b></h1>
https://www.geeksforgeeks.org/check-instance-15-puzzle-solvable/
