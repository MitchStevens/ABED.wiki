Ideally, every time one moves a piece, we deal with converting that to a circuit movement, simulating the movement on the current game and finally updates graphic components.

<p>addPiece()
add piece to current game at location  
eval game at location  
update pieces  </p>

<p>movePiece()
<br>remove piece from location
<br>add old piece at location
<br>eval game at old location
<br>eval game at new location
<br>update pieces</p>

<p>removePiece()
<br>  remove piece from location
<br>  eval game at location
<br>  update pieces</p>