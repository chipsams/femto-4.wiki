name|address|description
---|---|---
hi res          |`0x343____`|through some dark wizardry, when set to 1 it turns 1 pixel into two, halving the colour depth. hope you can find something cool to do with this! (also its a config option, in case you want to edit code with more horizontal space)
print cursor x  |`0x344____`|the x used by `print` (not yet implemented)
print cursor y  |`0x345____`|the y used by `print` (not yet implemented)
screen pal      |`0x346-349`|does not effect the screen, but does allow for accessing the many secret colours.
draw pal        |`0x34a-34d`|remaps most draw calls.
transparency pal|`0x34e-351`|if any of these values are > 0, then the colour is drawn in `spr` calls.
last draw x     |`0x352____`|for `lne`, `rct`, `frc`, etc. (theres a stat for this, and its more efficient most of the time to just call `rst`)
last draw y     |`0x353____`|^
stack pointer   |`0x35f____`|can effectively be used as stack height, but theres a stat for that, why waste bytes?
stack           |`0x360-3ff`|
sprites         |`0x400-7ff`|remember that each byte is 4 pixels on screen. (or 8 in hires mode!)
screen          |`0x800-aff`|
code            |`0xb00-fff`|(if you wanna self-modify some code, although i'd not reccomend it, as there is currently 0 bit maths.)