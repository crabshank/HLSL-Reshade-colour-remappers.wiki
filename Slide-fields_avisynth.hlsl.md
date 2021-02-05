Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5](https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5)

***
```
Input=...
 
Input.Shader("Slide fields_avisynth.hlsl",Param2="[<"yInt", 0, 20, 0>],[<"yOff", 0, 10, 0>],[<"fieldShift", -20, 20, 0>],[<"debug", 0, 1, 0>]f")

Input=ExecuteShader(last,Input)

Input
```
***

yInt - thickness of the bars

yOff - number of pixels to offset from the top

fieldShift - number of pixels to the left or right to shift each line of pixels to the side

debug - visualise the lines of pixels to be shifted
