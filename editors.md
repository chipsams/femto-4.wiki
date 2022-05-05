## code editor
selecting is done with shift & click or shift and move with the arrow keys. i'd reccomend the arrow keys option as its not riddled with wierdness.<br>
use ctrl+c to copy, and ctrl+v to paste. as far as i can tell, this should be fine 100% of the time, let me know if it isn't. ctrl+x copies then cuts. ctrl+a selects all text in the code editor.<br>
use ctrl+s to copy the cart (gfx included) to the clipboard, and ctrl+o to paste the cart. use ctrl+shift+s to save a png cart to your `%appdata%\love\femto-4` directory, and drag and drop to open the pngs (which currently have meaningless names, feel free to name em). a text file with its extension changed to `.f4` will be loaded on drag&drop, without needing to decode from an image. (its way less cool though)<br>
if on a line there is a colon, the editor will shift that line back so that the line number is replaced with the thing behind the colon. this special rendering is to assist with labels, and for the sake of code looking ok in the editor i'd reccomend keeping labels to 3 characters.<br><br>

click the "r" button or hit ctrl+r compile & run your code. any invalid lines will simply be skipped, and this has the unfortunate side effect of also ignoring label definitions on that line. for the time being, you must always have a valid instruction after a label. if at any point you wish to stop your code, simply hit backspace and you will be returned to the code editor.

**warning: for ease of development, escape is bound to "close everything without saving", so be careful!**
