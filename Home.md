CHECKLIST:
1. Öppna ett repo KLART
2. Fixa tillgänglighet KLART




CLASS: GameBoard<br>
METHODS:<br> 
generateMainFrame()<br>
generateTiles()<br>
<br>
<br>
CLASS: GameLogic<br>
<br>
FIELDS:<br>
int emptyTileCol, emptyTileRow -> Keeps track of the XY coordinates of the blank tile<br>
<br>
int[] solvedOrder -> Keeps track of the puzzle key. Example: a 2x2 puzzle will a array {1,2,3}<br>
<br>
GameBoard board -> a reference to the game board object and entailed tiles<br>
<br>
METHODS:<br>
isAdjentToEmpty()<br>
isPuzzledSolved()<br>
<br>
<br>
Lösningsbart system
https://www.geeksforgeeks.org/check-instance-15-puzzle-solvable/
