Use in Avisynth as below:

N.B Get this plugin: [https://github.com/mysteryx93/AviSynthShader/releases](https://github.com/mysteryx93/AviSynthShader/releases)

```
cd="C:\Program Files\AvsPmod"
LoadPlugin(cd+"\plugins\AviSynthShader-1.6.5\Shader-x64.dll")
Import(cd+"\plugins\AviSynthShader-1.6.5\Shader.avsi")

Input=...

Input.Shader("Linear_gamma_Avisynth.hlsl",Param2="[<"trn", 0, 9, 2>]f") #Rec. to linear RGB

Input=ExecuteShader(last, Input)

#ADD MORE SHADERS/FILTERS WITH LINEAR = TRUE (SAVES PROCESSING TIME)

Input.Shader("Linear_gamma_Avisynth.hlsl",Param2="[<"trn2", 0, 9, 3>]f") #Linear RGB to Rec.

Input=ExecuteShader(last, Input)

Input
```

trn(2):

0: sRGB -> linear RGB

1: linear RGB -> sRGB

2: Rec.(2020/601/709) RGB -> linear RGB

3: linear RGB -> Rec.(2020/601/709) RGB

4: gamma=2.2 -> linear RGB

5: linear RGB -> gamma=2.2

6: gamma=2.6 -> linear RGB

7: linear RGB -> gamma=2.6

8: gamma=2.4 -> linear RGB

9: linear RGB -> gamma=2.4