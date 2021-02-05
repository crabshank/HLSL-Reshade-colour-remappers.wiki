Choose fields_avisynth.hlsl

Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5](https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5)

***
```
LoadPlugin("...\Shader-x64.dll")

Import(cd+"\plugins\AviSynthShader-1.6.5\Shader.avsi")

Input=...

Input.Shader("Choose fields_avisynth.hlsl",Param2="[<"yInt", 0, 10,1>],[<"yOffs", 0, 10,0>]f")
Input=ExecuteShader(last, Input)
```
***


yInt - thickness of the bars

yOffs - number of pixels to offset from the top