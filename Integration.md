# How To: Integration of chessPy Engine.

### setup your instance:

```
from chessboard.py import Board

b = Board() # empty board
```

### Populate your instance:

`
b.populate()
`

### Display the board:

The board is stored in the _b.matrix_ variable in the following shape:
```
[
[Rook, Knight, Bishop, Queen, King, Bishop, Knight, Rook],
[Pawn, Pawn, Pawn, Pawn, Pawn, Pawn, Pawn, Pawn],
[None, None, None, None, None, None, None, None],
[None, None, None, None, None, None, None, None],
[None, None, None, None, None, None, None, None],
[None, None, None, None, None, None, None, None],
[Pawn, Pawn, Pawn, Pawn, Pawn, Pawn, Pawn, Pawn],
[Rook, Knight, Bishop, Queen, King, Bishop, Knight, Rook]
]
```
Where `Pawn` `King` `Queen` `Bishop` `Knight` `Rook` are all Objects from the [pieces.py](https://github.com/benobo1/chessPy/wiki/pieces.py) file.

### Move a piece:

```
b.move(b.matrix[6][3], [4][3]) # White plays e4
```
_b.move()_ takes 2 args, the Piece location: [row, column] and the new position of the Piece: [row, column].
The Move is made only if the it's its color's turn (i.e. white). Fo morre information, check [chessboard.py](https://github.com/benobo1/chessPy/wiki/chessboard.py)