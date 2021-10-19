Low_saturation_check_Avisynth.hlsl

Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases](https://github.com/mysteryx93/AviSynthShader/releases)

***
```
LoadPlugin("...\Shader-x64.dll")

Import(cd+"\plugins\AviSynthShader-1.6.5\Shader.avsi")

Input=...

Input.Shader("Low_saturation_check_Avisynth.hlsl",Param2="[<"grCol", 0, 2, 0>],[<"mtrc", 0, 1, 0>],[<"grynss", 0, 1, 0.015>]f")

Input=ExecuteShader(last, Input)
```
Input

***

grCol -

0/1/2: Black/Mid_grey/White (Colour to turn pixels with mtrc<=grynss)

***

mtrc - 

0/1: saturation/min(chroma,saturation) (Metric to use)

***

grynss- 

0-1: (Blacken/whiten pixels with mtrc<=grynss)

