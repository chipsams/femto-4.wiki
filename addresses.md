name|address|description
---|---|---
code            |`0000-0fff`|(if you wanna self-modify some code, although i'd not reccomend it, as there is currently 0 bit maths.)
hi res          |`1a00_____`|through some dark wizardry, when set to 1 it turns 1 pixel into two, halving the colour depth. hope you can find something cool to do with this! (also its a config option, in case you want to edit code with more horizontal space)
print cursor x  |`1a01_____`|the x used by `print` (not yet implemented)
print cursor y  |`1a02_____`|the y used by `print` (not yet implemented)
last draw x     |`1a03_____`|for `lne`, `rct`, `frc`, etc. (theres a stat for this, and its more efficient most of the time to just call `rst`)
last draw y     |`1a04_____`|^
screen pal      |`1a10-1b13`|does not effect the screen, but does allow for accessing the many secret colours.
draw pal        |`1a14-1a17`|remaps most draw calls.
transparency pal|`1a18-1a1b`|if any of these values are > 0, then the colour is drawn in `spr` calls.
audio pointer   |`1a20_____`|this value is multiplied by 4 and interpreted as an offset from 0x2600, the audio start.
stack pointer a |`1e00_____`|can effectively be used as stack height, but theres a stat for that, why waste bytes?
stack a         |`1e01-1eff`|
stack pointer b |`1f00_____`|
stack b         |`1f01-1fff`|
sprites         |`2000-22ff`|remember that each byte is 4 pixels on screen. (or 8 in hires mode!)
screen          |`2300-25ff`|
audio           |`2600-29ff`|this is a range of values which can be pointed to to change the channels pitch & volume. the audio format isn't great at the moment, but relatively simple to work with: 4 bits to pitch, 4 to volume. this means each byte in each 4 byte block corresponds to a channel.
