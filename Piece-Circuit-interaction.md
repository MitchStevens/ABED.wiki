``Ideally, every time one moves a piece, we deal with converting that to a circuit movement, simulating the movement on the current game and finally updates graphic components.

addPiece()
<ul>
<li>add piece to current game at location</li>
<li>eval game at location</li>
<li>update pieces</li>
</ul>

movePiece()
<ul>
<li>remove piece from location</li>
<li>add old piece at location</li>
<li>eval game at old location</li>
<li>eval game at new location</li>
<li>update pieces</li>
</ul>

removePiece()
<ul>
<li>remove piece from location</li>
<li>eval game at location</li>
<li>update pieces </li>
</ul>