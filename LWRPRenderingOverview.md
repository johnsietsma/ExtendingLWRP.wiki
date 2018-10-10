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