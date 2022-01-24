Selective_hue_rotate_xy_avisynth.hlsl

Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases](https://github.com/mysteryx93/AviSynthShader/releases)

***
```
LoadPlugin("...\Shader-x64.dll")

Import(cd+"\plugins\AviSynthShader-1.6.5\Shader.avsi")

Input=...

Input.Shader("Selective_hue_rotate_xy_avisynth.hlsl",Param2="[<"mde", 0, 11, 3>],[<"lin", 0, 1, 0>]f",Param3="[<"rd_hr", -180, 180, 0.00>],[<"og_hr", -180, 180, 0.00>],[<"yl_hr", -180,180,0.00>],[<"lm_hr", -180, 180, 0.00>]f",Param4="[<"gr_hr", -180, 180, 0.00>],[<"sg_hr", -180,180,0.00>],[<"cy_hr", -180,180,0.00>],[<"sb_hr", -180,180,0.00>]f",Param5="[<"bl_hr", -180,180,0.00>],[<"pr_hr", -180, 180, 0.00>],[<"pk_hr", -180,180,0.00>],[<"rp_hr", -180,180,0.00>]f")

Input=ExecuteShader(last, Input)
```

Input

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

lin - assume the input is linear rgb and output linear rgb

***

Rotate hues of pixels of these hue ranges/colours (-180deg to +180deg):

rd_hr - Red

og_hr - Orange__Brown

yl_hr - Yellow 

lm_hr - Chartreuse_Lime

gr_hr - Green

sg_hr - Spring_green

cy_hr - Cyan

sb_hr - Azure__Sky_blue

bl_hr - Blue

pr_hr - Violet__Purple

pk_hr - Magenta__Pink

rp_hr - Reddish_pink
