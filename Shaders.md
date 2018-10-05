# Shaders

You should just use the [Shader Graph](https://unity3d.com/shader-graph) if you can. But if you're porting existing shaders then this may help.

## Shader Differences
Although the same shading language is used by both, there are some key differences in how to write shaders for the LWRP and the default renderer.

### Tags
ShaderLab has [SubShader](https://docs.unity3d.com/Manual/SL-SubShaderTags.html) and [Pass](https://docs.unity3d.com/Manual/SL-PassTags.html) Tags to control render order and light modes.

SRP adds a `RenderPipeline` tag. For the LWRP this must be `"RenderPipeline" = "LightweightPipeline"`. This allows support for different pipelines within the same shader.

`LightMode` now has a `LightweightForward`, `SRPDefaultUnlit`, `ShadowCaster` and `DepthOnly` modes for the LWRP. Although it is possible to register new light modes in a custom render pass. See `ScriptableRenderPass.cs` for details.

### Pragmas
Unity has a number of different shader compilers and cross-compilers. SRP requires the [HLSLcc](https://github.com/Unity-Technologies/HLSLcc). On platforms that that use the OpenGL ES graphics API (for example Android), HLSLcc is not used by default.

Use this pragma to force it on: `#pragma prefer_hlslcc gles`

DirectX 9 is not supported, use this pragma to exclude it: `#pragma exclude_renderers d3d11_9x`

## Shader Language
Nothing has changed here, except you should use `HLSLPROGRAM`/`ENDHLSL` instead of `CGPROGRAM`/`ENDCG`. The CG version automagically adds `#include "HLSLSupport.cginc;` to your shader. LWRP has a different shader library, so it wont find that file.


### Shader Libraries
The default renderer includes a built-in [downloadable](https://unity3d.com/get-unity/download/archive) shader library. It has a bunch of useful macros and functions for lighting, tessellation, color space conversion, position transformation, etc. It also has a library of shaders that can be used or copied and modified. 

Most commonly shaders had `#include "UnityCG.cginc"`. But extra or different shaders includes can be used.

The SRP has a core library and a library for the LWRP and HDRP.

For LWRP, most shaders use `#include "Packages/com.unity.render-pipelines.lightweight/ShaderLibrary/Core.hlsl"`.

### Macros


### Handling Different Render Pipelines
Minimal cross-pipeline shader.

### Lighting

