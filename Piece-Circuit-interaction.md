``Ideally, every time one moves a piece, we deal with converting that to a circuit movement, simulating the movement on the current game and finally updates graphic components.

addPiece()
<ul><li>add piece to current game at location
</li><li>eval game at location
</li><li>update pieces
</li>

movePiece()
remove piece from location
add old piece at location
eval game at old location
eval game at new location
update pieces

removePiece()
remove piece from location
eval game at location
update pieces 