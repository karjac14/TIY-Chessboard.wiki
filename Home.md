####How is that example a Model of a chessboard?

  The model is consisted of arrays with an `array` named board. Each element represents a single block in a chessboard which have 64 in total.

  The pieces in model are as follows:

  King - 'K' , Queen - 'Q', Bishop - 'B', Knight - 'N', Rook - 'R' and Pawn - 'P'.

####How are moves recorded on the board?

  The moves are recorded by changing the position of the element (chess piece) to a new position. And then removing the last position represented by a empty element.

####What should happen when a piece is captured?

  When a piece is captured, it has to be replaced with the capturing piece from the opponent. And the piece captured will be removed from the array.


###User Stories:
Assumes this is a game between a human player versus computer

// The a human (player) will choose to start a game. App randomly chooses if player will control black or white set.

// The white will make the first move by clicking the desired piece and clicks again to the intended destination. First move should be coming from any pawn or knight.

// Black will make its first move. Same as above.

// Both team will take turns. Each piece can be clicked if it allowed to move and the destination block will be in accordance to rules of chess.

// Each piece can capture an opponent's piece by clicking the opposing piece to the targeted piece. The target piece will be ejected put of the board. 