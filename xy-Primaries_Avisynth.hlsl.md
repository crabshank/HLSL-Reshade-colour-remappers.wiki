Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases](https://github.com/mysteryx93/AviSynthShader/releases)

```
cd="C:\Program Files\AvsPmod"
LoadPlugin(cd+"\plugins\AviSynthShader\Shader-x64.dll")
Import(cd+"\plugins\AviSynthShader\Shader.avsi")

Input=...

Input.Shader("xy Primaries_Avisynth.hlsl",Param2="[<"to_r_x", 0, 1, 0.64>],[<"to_r_y", 0, 1, 0.33>]f",Param3="[<"to_g_x", 0, 1, 0.3>],[<"to_g_y", 0, 1, 0.6>]f",Param4="[<"to_b_x", 0, 1, 0.15>],[<"to_b_y", 0, 1, 0.06>]f",Param5="[<"mde", 0, 11, 1>],[<"lin", 0, 1, 0>]f")

Input=ExecuteShader(last, Input)

Input
```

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