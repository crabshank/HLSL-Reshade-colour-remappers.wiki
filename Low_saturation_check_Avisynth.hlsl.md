Low_saturation_check_Avisynth.hlsl

Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5](https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5)

***
```
LoadPlugin("...\Shader-x64.dll")

Import(cd+"\plugins\AviSynthShader-1.6.5\Shader.avsi")

Input=...

Input.Shader("Low_saturation_check_Avisynth.hlsl",Param2="[<"satu", 0, 1, 0.015>],[<"blk", 0, 1,1>]f")

Input=ExecuteShader(last, Input)
```
Input

***

satu - When the saturation of a pixel <= satu, it will turn the pixel black or white (according to blk)

***

blk - 

1/0: turn low saturation pixel black/white.

