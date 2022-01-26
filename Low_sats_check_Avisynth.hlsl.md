Low_saturation_check_Avisynth.hlsl

Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases](https://github.com/mysteryx93/AviSynthShader/releases)

***
```
LoadPlugin("...\Shader-x64.dll")

Import(cd+"\plugins\AviSynthShader-1.6.5\Shader.avsi")

Input=...

Input.Shader("Low_sats_check_Avisynth.hlsl",Param2="[<"sat_lo", 0, 1.000, 0.03>],[<"sat_hi", 0, 1.000, 0.17>]f")

Input=ExecuteShader(last, Input)
```
Input

***

sat_lo -

0 to 1: Blacken pixels with saturation < sat_lo

***

sat_hi - 

0 to 1: Make pixels with saturation >=sat_lo and <sat_hi grey