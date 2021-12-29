(White Point | Black Balance) Avisynth.hlsl

Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases](https://github.com/mysteryx93/AviSynthShader/releases)

***
```
LoadPlugin("...\Shader-x64.dll")

Import(cd+"\plugins\AviSynthShader-1.6.5\Shader.avsi")

Input=...

Input.Shader("White Point Avisynth.hlsl",Param2="[<"x", 0, 1, 0.312727>],[<"y", 0, 1,0.329023>]f",Param3="[<"r", -1,255, -1>],[<"g", -1, 255, -1>],[<"b", -1, 255, -1>]f",Param4="[<"useRGB", 0, 1, 0>],[<"mode", 0, 10, 1>],[<"debug", 0, 2, 0>],[<"debugVal", 0, 1, 0.015>]f",Param5="[<"x1", 0,1, 0.312727>],[<"y1", 0, 1,0.329023>],[<"convertToThisWP", 0, 1,0>],[<"linear", 0, 1, 0>]f")

#OR

#Input.Shader("Black Balance Avisynth.hlsl",Param2="[<"x", 0, 1, 0.312727>],[<"y", 0, 1,0.329023>]f",Param3="[<"r", -1,255, -1>],[<"g", -1, 255, -1>],[<"b", -1, 255, -1>]f",Param4="[<"useRGB", 0, 1, 0>],[<"mode", 0, 10, 1>],[<"debug", 0, 2, 0>],[<"debugVal", 0, 1, 0.015>]f",Param5="[<"x1", 0,1, 0.312727>],[<"y1", 0, 1,0.329023>],[<"convertToThisWP", 0, 1,0>],[<"linear", 0, 1, 0>]f")

Input=ExecuteShader(last, Input)
```
***

Input

### x/y - 

xy(Y) co-odinates for white point

### r/g/b - 

RGB value to turn greyscale

### useRGB - 

use r/g/b if 1, x/y if 0

### mode -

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

### debug & debugVal -

0 - none

1 - Outputs all pixels >= debugVal(0-1), and blacks out all pixels < debugVal in saturation.

2 - Outputs:

Saturation decreased: Hues from 157.5° (min) to 240° (max) (Cyan -> Blue)

Saturation increased: Hues from 307.5° (min) to 7.5° (max) (Magenta -> Orange)

Value (HSV): 1-debugVal

x1/y1 - Co-ordinated of the white point of the final output;

### convertToThisWP -

0 - Use D65

1 - Use x1/y1

### linear -

0 - Shader will process the data as if it were gamma-adjusted RGB

1 - Shader will process the data as if it were linear RGB