####How is that example a Model of a chessboard?

  The model is consisted of arrays with an `array` named board. Each element represents a single block in a chessboard which have 64 in total.

  The pieces in model are as follows:

  King - 'K' , Queen - 'Q', Bishop - 'B', Knight - 'N', Rook - 'R' and Pawn - 'P'.

####How are moves recorded on the board?

  The moves are recorded by changing the position of the element (chess piece) to a new position. And then removing the last position represented by a empty element.

####What should happen when a piece is captured?

  When a piece is captured, it has to be replaced with the capturing piece from the opponent. And the piece captured will be removed from the array.