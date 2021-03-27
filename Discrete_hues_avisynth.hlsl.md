Discrete_hues_avisynth.hlsl

Outputs a colour of a specific hue and specified value (outVal) to represent a pixel's colour, as specified in the hue ranges used in "Colour isolate_avisynth.hlsl".

Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5](https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5)

***
```
cd="C:\Program Files\AvsPmod"
LoadPlugin(cd+"\plugins\AviSynthShader-1.6.5\Shader-x64.dll")
Import(cd+"\plugins\AviSynthShader-1.6.5\Shader.avsi")

Input=...

Input.Shader("Discrete_hues_avisynth.hlsl",Param2="[<"outVal", 0, 1, 0.63>],[<"gry", 0, 2, 2>]f")

Input=ExecuteShader(last, Input)

Input
```
***

outVal - 0 to 1: The value of the HSV output colour.

gry - Output colour of greyscale pixels

0: Black

1: Mid-grey

2: White