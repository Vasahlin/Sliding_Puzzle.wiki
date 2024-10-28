CHECKLIST:
1. Öppna ett repo KLART
2. Fixa tillgänglighet KLART




<h1><b>CLASS: GameBoard</b></h1><br>
<br>
<b>FIELDS:</b><br>
int boardHeight, boardWidth -> dimensions for the board. Set by parameters of constructor.<br>
<br>
Tile[][] tiles -> A tile object has a JPanel field and this 2d-array constitutes the game board.<br>
<br>
GameLogic gameLogic -> a reference to the game board is passed to the constructor of the game logic object.<br>
<br>
<b>METHODS:</b><br> 
generateMainFrame()<br>
generateTiles()<br>
<br>


<h1><b>CLASS: GameLogic</b></h1><br>
<br>
<b>FIELDS:</b><br>
int emptyTileCol, emptyTileRow -> Keeps track of the XY coordinates of the blank tile<br>
<br>
int[] solvedOrder -> Keeps track of the puzzle key. Example: a 2x2 puzzle will a array {1,2,3}<br>
<br>
GameBoard board -> a reference to the game board object and entailed tiles<br>
<br>
<b>METHODS:</b><br>
isValidMove(int row, int col) -> Checks if the horizontal or vertical distance from pressed tile is within limits.<br><br>
moveTile(int row, int col) -> Updates coordinates from blank tile. Swaps values between empty and pressed tile if allowed by rule set.<br><br>
isPuzzledSolved() -> Iterates through game board tiles and checks if value pattern corresponds to solvedOrder.<br><br>
bottomRightTileEmpty() -> used in isPuzzleSolved. Rule set specifies the bottom right tile has to be blank.<br><br>
setEmptyTile(int x, int y) -> called while game board is created and in method moveTile. Updates fields representing the XY coordinates for the blank tile.<br><br>
setSolvedOrder(ArrayList<Integer> solvedOrder) -> sets the pattern for the solved puzzle. Called while creating the gameboard.<br><br>

<br>
<br>
Lösningsbart system
https://www.geeksforgeeks.org/check-instance-15-puzzle-solvable/
