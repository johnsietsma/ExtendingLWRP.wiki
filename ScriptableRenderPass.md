**DRAFT**

*DISCLAIMER*: This is not official documentation. This is a feature in preview, this documentation may get out of date quickly! See the [Home page](Home) for documentation links.

The see overview of [LWRP Rendering](LWRPRenderingOverview)

# What is a Render Pass?
A render pass in the LWRP quite a broad, but ultimately it will render something to a render target. Along the way it may also filter objects to be rendered, select shader passes to use, create and set render texture targets, set shader properties, change render settings and more.

# Creating a Custom Render Pass
All passes, including custom passes, are classes derived from [`ScriptableRenderPass`](https://docs.unity3d.com/Packages/com.unity.render-pipelines.lightweight@2.0/api/UnityEngine.Experimental.Rendering.LightweightPipeline.ScriptableRenderPass.html).



Render call will then set samplers, bind buffers, , issue draw calls.

Example

# Custom Passes
We want them at different points in the pipeline, eg after opaque and before transparent.



[Command Buffers](https://docs.unity3d.com/Manual/GraphicsCommandBuffers.html) can be used to 