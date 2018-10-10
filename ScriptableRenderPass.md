**DRAFT**

*DISCLAIMER*: This is not official documentation. This is a feature in preview, this documentation may get out of date quickly! See the [Home page](Home) for documentation links.

# Rendering a Frame
* Setup shader constants
* Setup camera data: HDR, MSAA, Shadows, Render Scale, PostProcessing, Stereo Rendering
* Cull objects: Frustum, occlusion, layers, visible lights
* Setup render data from camera data, visible lights, rendering features, platform, quality settings
* Setup renderer. Default or custom. Allocate resources, queue render passes (shadow, depth, fwd  opaque, custom, etc), configure pipeline state
* Execute passes
* Submit generated commands

# What is a Render Pass?
Renders the scene once. This can involve changing the global render state, such as blend modes or setting a render target.
Filtering

Render call will then set samplers, bind buffers, , issue draw calls.

Example

# Custom Passes
We want them at different points in the pipeline, eg after opaque and before transparent.



