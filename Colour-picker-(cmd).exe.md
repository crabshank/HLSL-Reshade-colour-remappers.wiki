This program monitors a pixel at a specific location (to track cursor position, hold Ctrl with F2's mode `(_x:..., y:..._)` or just move mouse with mode `(<x:..., y:...>)` ) for its colour.

Shortcuts:

* F2:
Toggles the modes that track cursor position holding Ctrl not to track cursor position, or track a fixed pixel.

* Ctrl:
Changes the pixel that the program monitors for its colour (if the mode switched by F2 gives output `(_x:..., y:..._)` or `(x:..., y:...)`).

* Shift:
Paste the current colour to the clipboard.

N.B. Source code in "colour_picker(_cmd).cpp"