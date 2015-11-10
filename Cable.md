Cable (implements Circuit)

A cable is a circuit with one input and 0-3 outputs.

params
* int capacity: How many inputs this circuit can accept. These must be powers of 2, probably only need {1, 2, 4, 8}
* boolean outputs: Which of the sides is this circuit going to transmit information to.
