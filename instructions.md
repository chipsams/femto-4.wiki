## instructions:
#### `sub/add <r1> <r2> <r3>` (add/subtract)
addition/subtraction command.
r3 = r1 +/- r2
#### `adc <r1> <sign> <value>` (add constant)
value can be 0-255 (outside of this range is undefined behavior).
#### `jmp <label>` (jump)
simply jumps unconditionally to execute at the given label (note that a label on an invalid line will not be tracked!)
#### `cjp <label>` (conditional jump)
jumps to the given label assuming the `t` register is greater than zero.
#### `tst [!/not] <r1> <cond> <r2>` (test)
sets the t register according to the result of the comparison. most condition formats are supported, if one is discovered to not exist then feel free to create an issue.
#### `plt <r1> <r2> <r3>` (plot)
plots a pixel on screen at the co-ordinates r1,r2 of color r3.