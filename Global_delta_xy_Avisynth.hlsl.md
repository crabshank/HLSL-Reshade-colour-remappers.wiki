Global_delta_xy_Avisynth.hlsl

***

### NOTE!

Adjusting `st_d` with `lin` at 0 and 1 is a good way to tell if you should use linear settings for my plugins for your media.

***

Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases](https://github.com/mysteryx93/AviSynthShader/releases)

***
```
LoadPlugin("...\Shader-x64.dll")

Import(cd+"\plugins\AviSynthShader-1.6.5\Shader.avsi")

Input=...

Input.Shader("Global_delta_xy_Avisynth.hlsl",Param2="[<"av_g", 0, 1, 1>],[<"av_lg", 0, 1,0>],[<"dbg", 0, 2, 0>],[<"dbg_v", 0, 1,0.015>]f",Param3="[<"lin", 0, 1, 0>],[<"mde", 0, 11, 3>],[<"dbg_t", 0, 1, 0>]f",Param4="[<"rd_d", -1, 1, 0.000>],[<"gr_d", -1, 1, 0.000>],[<"bl_d", -1, 1, 0.000>]f",Param5="[<"st_d", -1, 1, 0.000>],[<"rgb_d", -1, 1, 0.000>],[<"Y_d", -1, 1, 0.000>]f",Param6="[<"rd_h", 0, 1, 1>],[<"og_h", 0, 1,1>],[<"yl_h", 0, 1,1>],[<"lm_h", 0, 1, 1>]f",Param7="[<"gr_h", 0, 1, 1>],[<"sg_h", 0, 1,1>],[<"cy_h", 0, 1,1>],[<"sb_h", 0, 1,1>]f",Param8="[<"bl_h", 0, 1, 1>],[<"pr_h", 0, 1,1>],[<"pk_h", 0, 1,1>],[<"rp_h", 0, 1,1>]f")

Input=ExecuteShader(last, Input)
```
Input

***

av_g - avoid_grey: have less effect on low saturation areas

***

av_lg - avoid_light: have less effect on bright areas

***

dbg - 

1: activate debug mode to highlight areas of low saturation

2: activate debug mode to highlight areas of low saturation or low chroma (whichever's lower)

***

dbg_v - highlight areas where saturation (or min(saturation,chroma), if dbg==2) is less than this value if dbg==1.

***

lin -

0 -> Apply gamma correction based on 'mde'

1 -> Assume the input is linear rgb and output linear rgb

***

mde -

the colour space of the input:

0 - sRGB

1 - Rec. 601 NTSC

2 - Rec. 601 PAL

3 - Rec. 709

4 - Rec. 2020

5 - DCI-P3

6 - Display P3

7 - Orginal NTSC (47 CFR § 73.682 - TV transmission standards)

8 - Rec. 601 D93 (Use for Japanese media)

9 - Rec. 709 D93 (Some Japanese media may use this)

10 - DCI-P3 (D60/ACES)

11 - Original NTSC D65

***

dbg_t -

0 - turn pixels where saturation is less than dbg_v black (if dbg==1)

1 - turn pixels where saturation is less than dbg_v white(if dbg==1)

***

rd_d - increase/decrease red channel

***

gr_d - increase/decrease green channel

***

bl_d - increase/decrease blue channel

***

st_d - increase/decrease saturation channel

***

rgb_d - increase/decrease all rgb channels

***

Y_d - increase (xy/X)Y(Z) channel

***

Disable/Enable (0/1) on pixels of these hue ranges/colours:

rd_h - Red

og_h - Orange__Brown

yl_h - Yellow 

lm_h - Chartreuse_Lime

gr_h - Green

sg_h - Spring_green

cy_h - Cyan

sb_h - Azure__Sky_blue

bl_h - Blue

pr_h - Violet__Purple

pk_h - Magenta__Pink

rp_h - Reddish_pink
