Ideally, every time one moves a piece, we deal with converting that to a circuit movement, simulating the movement on the current game and finally updates graphic components.

<p>addPiece()
<br>add piece to current game at location
<br>eval game at location
<br>update pieces</p>

<p>rotPiece()
<br>rot piece in current game
<br>eval game at piece location
<br>update pieces</p>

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