Welcome to the conchess wiki!

# Requirements:

board representation
* each square is one object (could also be represented by two-dimensional array)
* squares know if piece (and which piece) is on them (pieces also know which squares they are on)
* board needs to be traversed by file and then rank for visualization

pieces
* are stored in array
* have a unique id that corresponds to position in storage array
* know where they are
* can tell if it can take a given square (for testing for check)
    * list all possible moves
    * check if square is in list of possible moves
* make a move
    * adjust old square (no more piece)
    * adjust new square (piece there)

moving for pieces
each piece has a move-set based on its type and color (color is only relevant for pawns)
rook
* can change either rank or file
knight
* three along one dimension and then two in the other 
bishop
* change both rank and file at the same time --> diagonal
queen
* either like rook or like bishop
pawn
* one forward
* one diagonal forward for eating pieces
* turn into any other piece when reaching the opposite rank
* do the en passant thing
king
* one square in any direction

turning pieces and positions into visualization and FEN
visualization and FEN can be done at the same time:
* loop through files
* loop through ranks and draw 

making a move
* player enters piece and move according to notation
* check if move is valid (can piece move there)
* `check_at_turn_start` is active --> check if king would still be in check after move
* if both tests are ok, allow move, else ask for different move

how to detect check mate and draw?  
all possible moves lead to a check  
draw  
* `check_at_turn_start` flag is off
check mate  
* `check_at_turn_start` flag is on
--> detecting draw and check mate is the same, just starting condition is different.  
* create list of all possible moves
* for each move
    * create temporary board
    * make move on temporary board
    * check for check
        * some pieces can be excluded from checking
        * pawns that arent one rank ahead and in adjacant file of king
        * knights that are more that 3 squares away
        * rooks that arent in the same rank or file
        * bishops that are in the same rank or file

Castling
* 4 castle flags (one for each color and direction)
* turn flags off if either the king or one of the pieces in that direction has moved

test for check
* check at the start of the turn
* loop through all opponent pieces
* check if piece could take kings square
* activate `check_at_turn_start` flag

collision detection/line of sight
--> how far can pieces move
--> are pieces checking opponent king

Move
* defined as piece doing the move and square where it goes
