This program monitors a pixel at a specific location (to track cursor position, hold Ctrl with F2's mode `(_x:..., y:..._)` or just move mouse with mode `(<x:..., y:...>)` ) for its colour.

Colour_picker_count.exe has a count of the number of black pixels on the screen and retains the colour at the tracked pixel location with the most black pixels. This is for specific use with the '2D' Reshade shaders, to keep tack of the best white point using the blackout debug option. 

***

Shortcuts:

* F2:
Toggles the modes that track cursor position holding Ctrl not to track cursor position, or track a fixed pixel.

* Ctrl:
Changes the pixel that the program monitors for its colour (if the mode switched by F2 gives output `(_x:..., y:..._)` or `(x:..., y:...)`).

* Shift:
Paste the current colour to the clipboard.

***
### Colour_picker_count only:

* Alt:

Hold alt to stop the count of black pixels.

* F7:

Reset count of black pixels.

***

N.B. 

* Source code in "colour_picker(_count).c"

* Make sure to run the .exe as administrator! Otherwise the shortcuts won't work when the window is not in focus.

* If started with display scaling active, it will adjust to it, but if display scaling is changed whilst it is running then click on the window and use the mousewheel to force the program to re-adjust.