CHECKLIST:
1. Öppna ett repo KLART
2. Fixa tillgänglighet KLART



Lösningsbart system
https://www.geeksforgeeks.org/check-instance-15-puzzle-solvable/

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
CLASS: GameState<br>
METHODS:<br>
moveTile()




Klass Tile:
JButton
value: 0 - max

Klass: GameBoard
Tile[][]
int boardHeight, boardWeidth
list<int> storlek height * weidth
list.shuffle {2,5,}