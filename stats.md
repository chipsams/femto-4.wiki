the stat command has many possible values, and it's critical for input, so it makes sense to provide a full list here. have fun!
name | usage
:-- | :--
inputs |
`btn_l/r/u/d`| returns if the corresponding direction is pressed.
`btn_z/x/c`| returns if the given key is down
`mouse_x` | returns the mouse x position in femto pixels, or -1 if it isn't on screen.
`mouse_y` | returns the mouse y position in femto pixels, or -1 if it isn't on screen.
`mouse_lb` | returns the state of the left mouse button as a value either 0 or 1.
`mouse_mb` | returns the state of the middle mouse button as a value either 0 or 1.
`mouse_rb` | returns the state of the right mouse button as a value either 0 or 1.
other |
`cpu`| returns the remaining cpu budget for this frame.
`stk_size`| returns the number of items on the stack.
`peek`| returns the top of the stack.