Welcome to the Wiki!

N.B. 

* Many Reshade shaders will not work without "xyY_funcs.fxh"!

* Most colour correction shaders here ('_xy' ones) rely on you knowing the primaries (e.g. Rec601/709, sRGB etc.) of the source; if you do not know the primaries you can use the 'xy primaries' shader to adjust them to whatever looks right (even better if you have colour bars or some reference) or just guess based on which mode yields the best results when shaders are applied, or an educated guess e.g.:

> * Standard definition British/French media -> Rec. 601 PAL
> * Standard definition Japanese media -> Rec. 601 D93
> * High definition (Japanese) media -> Rec. 709 (D93)
> 
> etc.

e.g. If you have media with colour bars (or some other reference for pure RGB), select a colour space (to conver the media to) in 'xy primaries' and adjust the parameters until the RGB values have hues of 0/120/240° respectively.

* It is possible to use Reshade in real-time, on any window or the desktop, using OBS.

* White point shaders convert to D65 for ****all**** colour spaces.

* 'Global_delta_xy2.fx' has exactly the same code as 'Global_delta_xy.fx', just there if you need an extra layer of adjustments.

***

* Rec. 601 D93 and Rec. 601 NTSC have the same primaries.

* DCI-P3 [(D60/ACES)] and Display P3 have the same primaries.

Thus, if you have used 'White Point' to convert the below colour spaces to D65, for all shaders afterwards use the space after `->` below:

* **Linear** DCI-P3 [(D60/ACES)] -> **Linear** Display P3 (The transfer functions are different)

* Rec. 601 D93 -> Rec. 601 NTSC

* Rec. 709 D93 -> Rec 709

* Original NTSC -> Original NTSC D65