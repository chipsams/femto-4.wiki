### maths-y stuff
#### `sub/add/mul/div` (add/subtract/multiply/divide)
usage: `sub/add/mul/div <r1> <r2> <r3>`<br>
cost: 1 cycle<br>
preforms the operation on r1 and r2, stores the results in r3.
#### `xor/and/bor` (bitwise xor/and/or)
cost: 1 cycle<br>
basically identical in function to the maths operators in syntax.
#### `shf` (bitshift)
usage: `shf <r1> <r2> <r3>`<br>
cost: 1 cycle<br>
negative r2 means shift right, positive means shift left.<br>
basically identical in function to the maths operators in syntax.
#### `adc` (add constant)
usage: `adc <r1> [sign] <value>`<br>
cost: 1 cycle<br>
value can be 0-255 (outside of this range is undefined behavior, but it does just wrap around in the current version of femto.)
#### `ldc` (load constant)
usage: `ldc <r1> [sign] <value>`<br>
cost: 1 cycle<br>
loads a constant value into r1. this has a substantially larger max size than `adc`
#### `mov` (move)
usage: `mov <r1> <r2>`<br>
cost: 1 cycle<br>
sets r2 to the value of r1.
#### `swp` (swap)
usage: `swp <r1> <r2>`<br>
cost: 1 cycle<br>
sets r1 to r2 and r2 to r1.
#### `lob` (load object, although i'm not sure thats accurate?)
usage: `lob <addr r/n> <format> [mode] <reg r> [reg r] [reg r] ...<br>
cost: 1 cycle<br>
a versatile command, i think! can allocate up to 8 registers in a single command, mapping them to a memory address.
format:
| name | femto | range |
| :--  | :---- | :--------- |
|unsigned byte | `u8` | `   0 -  255` |
|signed byte   | `s8` | `-128 -  127`|
|number        | `n ` | i don't remember the range, but its a double so it should be pretty good. 8 bytes wide, and a floating point. |


examples:<br>
make register `c` into a stack identical to a standard femto stack, located at `0x3000`:<br>
`lob 0x3000 u8 stk c`<br>
note that stacks do not currently have any spacing rules, and therefore you should really only be using 1 register in a `lob` command in `stk` mode.<br>
load both x and y as floats from memory at `0x3400`:<br>
`lob 0x3400 n x y`<br>
y would be at `0x3408` here.<br>
mess with code in horrible unpredictable ways:<br>
`lob 0x0 n reg a b c x y t stka stkb`<br>
now every single register setting will mess with a lot of bytes of code, have fun.
### conditions/jumps
#### `jmp` (jump)
usage: `jmp <label>`<br>
cost: 0.5 cycles<br>
simply jumps unconditionally to execute at the given label (note that a label on an invalid line will not be tracked!)
examples:<br>
draw a red diagonal line.
```
adc c +1
lop:adc x +1
plt x x c
jmp lop
```
#### `cjp` (conditional jump)
usage: `cjp <label>`<br>
cost: 0.5 cycles<br>
jumps to the given label assuming the `t` register is greater than zero.
draw a pattern 11 px wide:
```
adc a +11
skp:flp
adc x +1
adc c +1
plt x y c
tst x < a
cjp skp
sub x x x
adc y +1
flp
jmp skp
```
#### `fun` (function call)
usage: `fun [stack a/b] <label>`<br>
cost: 0.5 cycles<br>
jumps to a label, but also has the side effect of pushing the current address to stkb (or stack a if specified), as two bytes. best hope stkb is actually a stack of u8's!<br>
`fun a my_function` (pushes current pc to the A stack)<br>
`fun b my_function` (pushes current pc to the B stack)<br>
`fun my_function` (pushes current pc to the B stack)<br>
#### `cfn` (conditional function call)
usage: `cfn [stack] <label>`<br>
cost: 0.5 cycles<br>
similar behavior to `cjp`, but also does the stack thing that `fun` does.
#### `ret` (return)
usage `ret [stack a/b]`<br>
cost: 1 cycle<br>
pops two numbers off the specified stack, and jumps to that address. 
#### `tst` (test)
usage: `tst [!/not] <r1> <cond> <r2>`<br>
cost: 0.5 cycles<br>
sets the t register according to the result of the comparison. most condition formats are supported, if one is discovered to not exist then feel free to create an issue.
examples:
(these examples use the values a=1,b=2 and c=-4)
```
                #t:
tst a > b       #0
tst a != b      #1
tst ! a == b    #1
tst b > c       #1
tst not a ~= a  #1
```
### graphics/game-y stuff
#### `stt/stat/get` (stat)
usage: `stt <stat> <r1>`
cost: 10 cycles<br>
sets the value of r1 to the value of the stat. get a full list [[here|stats]]. this command is how all input is read, and unless i accidentally forget, there will be no hidden stats.
#### `cls` (clear screen)
usage: `cls <r/n c>`<br>
clears the screen to the given colour
#### `plt` (plot)
usage: `plt <r x> <r y> <r/l c>`<br>
cost: 1 cycle<br>
plots a pixel on screen at the co-ordinates x,y of colour c.
#### `rst` (reset)
usage: `rst <r x> <r y> <r c>`<br>
the last register basically does nothing but you still have to put it there for now. this draws nothing but updates the last position used by `lne`, `rct` and `frc`
#### `lne` (line)
usage: `lne <r x> <r y> <r c>`<br>
cost: 1+w*h/64 cycles<br>
the line draws from the last position to x,y of color c.
#### `rct` (rectangle)
usage: `rct <r x> <r y> <r c>`<br>
cost: 1+w+h cycles<br>
same behavior essentially as `lne`, draws the outline of a rectangle.
#### `frc` (filled rectangle)
usage: `frc <r x> <r y> <r c>`<br>
cost: 1+w*h/16 cycles<br>
same behavior as `rct`, drawing a filled rectangle.
#### `crc` (circle)
usage: `crc <r x> <r y> <r r> <r/l c>`<br>
cost: r^2/8+10<br>
draws the outline of a circle at x,y, with radius r and colour c.
#### `fcc` (filled circle)
usage: `fcc <r x> <r y> <r r> <r/l c>`<br>
cost: r^2*2+20
#### `spr` (sprite)
usage: `spr <r/n sp> <r x> <r y> [r/n w] [r/n h] [r/true/false flipx] [r/true/false flipy]`<br>
cost: w\*h*8+10 cycles<br>
sprites go from 0-15 in a row, then the next row goes 16-31.
#### `flp` (flip)
usage: `flp`<br>
cost: all remaining cycles<br>
ends the current frame. good practice to ensure that only complete frames are drawn, however if cpu goes overbudget then partial frames may still be displayed.
#### `tpal` (transparent pallette)
if 1, the colour is drawn in `spr` calls, if 0, it isn't.
```
ldc c 1
tpal 0 c
```
would make sprites not have any transparency at all, as colour 0 is initialized to 0.
(registers won't work for the pallete index)
#### `spal` (screen pallette)
identical to tpal exept for the screen pallette.
#### `pal` (draw pallette)
remaps all draw calls colours.

### memory magic
#### `pek` (peek)
usage: `pek <address/r> <r>`
cost: 1 cycle
writes into memory at the given address as an unsigned byte.
#### `pok` (poke)
usage: `pok <address/r> <r>`
cost: 1 cycle
reads from memory at the given address as an unsigned byte.<br>
see the [[address map|addresses]] here!
#### `mset` (memory set)
usage: `mset <target address/r> <value n/r> <span n/r>`<br>
cost: 1 + span/8 cycles<br>
set every value from the `target` address to before the `target` address + `span` to the value given.
#### `mcpy` (memory copy)
usage: `mcpy <from address/r> <to address/r> <span n/r>`<br>
cost: 1 + span/4 cycles<br>
moves a chunk of memory from `from` of width `span` to `to`. the full operation happens "at once", and will not conflict with the area the data is being taken from. (e.g. you could memcpy an area one byte forward without it failing)
### misc
#### `deb` (debug)
usage `deb <r1>`<br>
cost: 1 cycle<br>**warning: deb is far more taxing on your real machine due to interacting with standard output, and may thereby freeze femto!**<br>
prints `debug: <name of register> <value of register>` to output. (project is currently configured to launch with a terminal, however this will also work if you simply launch femto from the command line)
any standard register read/write effects will still be triggered.