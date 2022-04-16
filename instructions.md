**all costs can be higher in the case of some [[registers]]!**
#### `sub/add` (add/subtract)
usage: `sub/add <r1> <r2> <r3>`<br>
cost: 1 cycle<br>
addition/subtraction command.<br>
r3 = r1 +/- r2
#### `adc` (add constant)
usage: `adc <r1> <sign> <value>`<br>
cost: 1 cycle<br>
value can be 0-255 (outside of this range is undefined behavior).
#### `jmp` (jump)
usage: `jmp <label>`<br>
cost: 0.5 cycles<br>
simply jumps unconditionally to execute at the given label (note that a label on an invalid line will not be tracked!)
#### `cjp` (conditional jump)
usage: `cjp <label>`<br>
cost: 0.5 cycles<br>
jumps to the given label assuming the `t` register is greater than zero.
#### `tst` (test)
usage: `tst [!/not] <r1> <cond> <r2>`<br>
cost: 0.5 cycles<br>
sets the t register according to the result of the comparison. most condition formats are supported, if one is discovered to not exist then feel free to create an issue.
#### `plt` (plot)
usage: `plt <r1> <r2> <r3>`<br>
cost: 1 cycle<br>
plots a pixel on screen at the co-ordinates r1,r2 of color r3.