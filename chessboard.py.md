# chessboard.py: file containing the board logic

## Objects:

_Board_ 

***

## _Board_ :

### Args:

None

### Built-in functions:

`populate(self)` // Initializes the board, stored in the `matrix` var, on the creation of an instance, Board.matrix has it values defined to None. After population, the pieces are on the board, the empty cases keep the None value.

`is_valid_move(self, Piece, new_pos)` // Checks if the move (new_pos) is valid for a given Piece. `is_valid_move(Board.matrix[PieceRow][PieceCol], [newRow, newCol])` _example: Board.is_valid_move(b.matrix[6][1], [5, 1])_

`move(self, Piece, new_pos)` // Calls the `is_valid_move()` function to check if the move is valid, if True updates the Board instance and Piece.pos value.