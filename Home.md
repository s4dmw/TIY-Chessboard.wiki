Creating a two-dimensional array

The following creates a chess board as a two dimensional array of strings. The first move is made by copying the 'p' in (6,4) to (4,4). The old position (6,4) is made blank.
```
var board = [ 
  ['R','N','B','Q','K','B','N','R'],
  ['P','P','P','P','P','P','P','P'],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  ['p','p','p','p','p','p','p','p'],
  ['r','n','b','q','k','b','n','r'] ];

console.log(board.join('\n') + '\n\n');

// Move King's Pawn forward 2
board[4][4] = board[6][4];
board[6][4] = ' ';
console.log(board.join('\n'));
```
Here is the output:
```
R,N,B,Q,K,B,N,R
P,P,P,P,P,P,P,P
 , , , , , , , 
 , , , , , , , 
 , , , , , , , 
 , , , , , , , 
p,p,p,p,p,p,p,p
r,n,b,q,k,b,n,r

R,N,B,Q,K,B,N,R
P,P,P,P,P,P,P,P
 , , , , , , , 
 , , , , , , , 
 , , , ,p, , , 
 , , , , , , , 
p,p,p,p, ,p,p,p
r,n,b,q,k,b,n,r
```

#### Questions: 
- How is that example a Model of a chessboard?
  - it consists of an 8x8 grid of spaces that represent the squares on a chessboard
- What are the representations of the pieces?
  - uppercase and lowercase letters represent the pieces. uppercase represent one "side", lowercase represent the other "side"
- What attributes of the pieces are represented?
  - the first letter of the name of each piece type
- What attributes of the board are represented?
  - the 8x8 grid
- How are moves recorded on the board?
  - by placing the letter representing the moved piece in the space the piece was moved to
- What should happen when a piece is captured?
  - that piece/letter should be deleted from the array