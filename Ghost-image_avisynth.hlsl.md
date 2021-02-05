Ghost image_avisynth.hlsl

Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5](https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5)

***
```
LoadPlugin("...\Shader-x64.dll")

Import(cd+"\plugins\AviSynthShader-1.6.5\Shader.avsi")

Input=...

Input.Shader("Ghost image_avisynth.hlsl",Param2="[<"fieldShiftX", -25, 25, 0>],[<"fieldShiftY", -25, 25, 0>]f")

Input=ExecuteShader(last, Input)
```
***


fieldShiftX - Blend image with pixels this far away horizontally

fieldShiftY - Blend image with pixels this far away vertically