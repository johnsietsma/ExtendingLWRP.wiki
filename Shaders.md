# Shaders

You should just use the [Shader Graph](https://unity3d.com/shader-graph) if you can. But if you're porting existing shaders then this may help.

## Shader Differences
Although the same shading language is used by both, there are some key differences in how to write shaders for the LWRP and the default renderer.

### Pragmas
Unity has a number of different shader compilers and cross-compilers. SRP requires the [HLSLcc](https://github.com/Unity-Technologies/HLSLcc). On platforms that that use the OpenGL ES graphics API (for example Android), HLSLcc is not used by default.

Use this pragma to force it on: `#pragma prefer_hlslcc gles`

DirectX 9 is not supported, use this pragma to exclude it: `#pragma exclude_renderers d3d11_9x`

## Shader Language
Nothing has changed here, except you should use `HLSLPROGRAM`/`ENDHLSL` instead of `CGPROGRAM`/`ENDCG`. The CG version automagically adds `#include "HLSLSupport.cginc;` to your shader. LWRP has a different shader library, so it wont find that file.


### Shader Libraries
Core.hlsl vs UnityCG.hlsl

### Macros


### Handling Different Render Pipelines
Minimal cross-pipeline shader.

### Lighting

