# Screen rendering
## screen_blocks
This is a 2D list which contains all the blocks on screen. If a block is in the position specified, a block ocjest should be placed. If there should be nothing there to render, `None` should be used instead.

Data can be taken from the list like this:

`data = screen_blocks[y][x]`