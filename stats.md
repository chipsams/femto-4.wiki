the stat command has many possible values, and it's critical for input, so it makes sense to provide a full list here. have fun!
name | usage
:-- | :--
inputs |
`btn_l/r/u/d`| returns if the corresponding direction is pressed.
`btn_z/x/c`| returns if the given key is down
`mouse_x` | returns the mouse x position in femto pixels, or -1 if it isn't on screen.
`mouse_y` | returns the mouse y position in femto pixels, or -1 if it isn't on screen.
`mouse_lb` | returns the state of the left mouse button as a value, either 0 or 1.
`mouse_mb` | returns the state of the middle mouse button as a value, either 0 or 1.
`mouse_rb` | returns the state of the right mouse button as a value, either 0 or 1.
drawing |
`last_x` | returns the last drawing position used by [[lne|https://github.com/chipsams/femto-4/wiki/instructions#lne-line]], [[rct|https://github.com/chipsams/femto-4/wiki/instructions#rct-rectangle]] and [[frc|https://github.com/chipsams/femto-4/wiki/instructions#frc-filled-rectangle]]
`last_y` | see above ^
`print_x`| currently useless. stores the cursor for the print command.
`print_y`| see above ^
other |
`cpu`| returns the remaining cpu budget for this frame.
`stk_a_size`| returns the number of items on the second stack.
`stk_a_peek`| returns the top of the first stack.
`stk_b_size`| ^ but for `stkb`
`stk_b_peek`| ^
`rnd`       | returns a random number between 0 and 1.
`rnd_byte`  | returns a random integer between 0 and 255.