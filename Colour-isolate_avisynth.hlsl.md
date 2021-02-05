Colour isolate_avisynth.hlsl

Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5](https://github.com/mysteryx93/AviSynthShader/releases/tag/v1.6.5)

***
```
cd="C:\Program Files\AvsPmod"
LoadPlugin(cd+"\plugins\AviSynthShader-1.6.5\Shader-x64.dll")
Import(cd+"\plugins\AviSynthShader-1.6.5\Shader.avsi")

Input=...

Input.Shader("Colour isolate_avisynth.hlsl",Param2="[<"hue", 0, 13, 1>],[<"split", 0, 1,0>],[<"flip_split", 0, 1,0>],[<"split_pos", 0, 1,0.5>]f",Param3="[<"from", 0,360, 0>],[<"to", 0, 360, 360>]f")

Input=ExecuteShader(last, Input)

Input
```
***

hue - 0-13

0 - greyscale

1-red 

2-orange/brown 

3-yellow

4-chartreuse/lime

5-green

6-spring green

7-cyan

8-azure/sky blue

9-blue

10-violet/purple

11-magenta/pink

12-reddish pink

13-Custom

split - 0/1 (on/off); split the screen between shader on and just the input

flip_split - 0/1; change which sides shader on/off show on

split_pos - 0 to 1; 0.5 is straight down the middle.

from/to - shows the range of hues when hue=13