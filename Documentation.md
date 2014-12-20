#### Synopsis

_lightsPreview_ allows the artist to launch Arnold renders from Maya directly into an RV Framebuffer, preview all AOVs simultaneously and decide which passes she will ultimately need before data are pushed to the renderfarm.


_lightsPreview_ needs one Maya scene (in .mb or .ma file format) containing multiple [AOV](https://support.solidangle.com/display/AFMUG/AOVs) channels organised in layers. The internal output driver internally converts all layers to RGBA and re-arranges them so that the RGBA layer comes first. When a render via _lightsPreview_ is executed, an RV session containing the on-going render opens up. The session remains open while Maya is active so that each successive kick -triggered either through Maya or directly from RV- is merged into the existing session.

I used RV’s [Network Protocol](http://www.tweaksoftware.com/static/documentation/rv/current/html/rv_reference.html#Chapter_13_Network_Communication) for communication Arnold over a socket. The mechanism is designed to function like a “chat” client and allows one to send pixels to a running RV session as they are rendered via Arnold. Once a connection is established, messages can be sent and received including arbitrary binary data.  
Note that two different ports are used: one for the Arnold-to-RV via the BB_RV_Driver and one for the RV-to-Maya. This way we have control over data in case Maya crashes. The ports are initialized with two default values that are configurable.


#### Motivation

Maya's [RenderView](http://download.autodesk.com/global/docs/maya2014/en_us/index.html?url=files/Rendering_Windows_and_Editors_Render_View_toolbar.htm,topicNumber=d30e718980)
is outdated, an [Arnold-to-Mplay](https://vimeo.com/16449143) render was of limited functionality, hence the recent [Arnold to Houdini](http://www.solidangle.com/arnold/arnold-for-houdini/) official release.

#### Features

➢ RVlive Render Button in Maya

Maya's RenderView is completely ignored. First, the artist needs to customize the size of the rendered image at Maya's Global Render Settings Menu -not sure whether the option Maintain Width/Height ratio affects renders. Then she can kick as many Maya-to-RV renders as needed. Similar to rendering an *.ass file via the command line, the artist can also customize Arnold's kick options (see kick --help) by right-clicking the RVlive button.


➢ Render History Folder & Render Stack under Stacks in RV

Successive renders are contained in a custom RV Stack, namely Render Stack under Stack, which is hierarchically arranged in a bottom-to-top fashion, see Figure [missing]. The first render representing the original plate is placed at the bottom of the Render Stack and each subsequent render is added at the top. Note that the Default Stack Input, which sorts renders in an inverse manner, is also visible. The artist can also manually rearrange Inputs when Render Stack is selected in the usual manner. The last render remains visible until a new render kicks in. It is not hard for a developer to synchronize the Source and Stack layers, so that the artist can draw a layer in-between the background and foreground without the need to manually customize the order of layers.

Additionally, renders under Sources are organized into a Render History Folder so that only the last render remains visible. Currently, all AOV channels appear as different layers under Sources, see Figure [missing]. Ideally, artist should export the multiple EXR channels (layers) of a single-render into a single EXR image. As for May 20124, it is not possible to write a multi-layer EXR on RV/RVIO.

RV handles multi-layer image files like OpenEXR. You can choose which layer to view and cache, and compare layers with A/B wipes or layouts. RV's RVImageSource property determines what RV can handle from an EXR. RVImageSources can have multiple Views, each of which might have multiple layers. Note that all Views need to have the same number of layers - in contrast with Nuke, no inconsistencies are allowed.

➢ The Maya Render Menu in RV

This Menu -missing- allows the user to: 1) kick a new render directly from RV by selecting the Render option, 2) select only one Region Of Interest (ROI) to be rendered by dragging the middle-mouse button while holding the Shift button, see Render Region option, 3) cancel the ongoing render, see Cancel Render option, 4) change the default Maya command port number via the Configure option. Note that the Render Region functionality takes into account any Zoom or Pan applied at the existing render. The user is able to run multiple Arnold sessions in parallel and render images in the same RV session.

➢ Naming conventions

When using a fixed Media Name as for the RV session, consecutive renders are stacked as render-frames in the media. One might not necessarily want renders to get the names of the original frames so we provide support for adding a TimeStamp into the Media Name under Maya Global Render Settings: For instance, assume 'yo' is added as a pre-fix to the media name global Render Settings Menu in Maya. When Timestamp is turned on, Media Name appears as 'yo-yyyy-mm-dd_hh-mm-ss', as shown at the Figure [missing].


➢ Known Issues

When the user draws a region on a previous Render and hits the Render Region under the RV Maya Render Menu, the Normalized region Area (0-1) is computed and the actual region’s coordinates (in floating point precision arithmetic) are sent over to Maya via a MEL command so that a new render occurs. Note that Arnold's -rg kick flag expects integers as input, but the underlying truncation (from float to integer) is negligible. We document this issue for completion. For instance:

_[Maya Render]_ command in RV computes the

Normalized area (0.380814, 0.158067) -> (0.600775, 0.572311)

_[Maya Render]_ Send command: 

`bb_renderRegion 100.697693 182.325577 365.813934 287.906982;`

which corresponds to

`kick -rg 433.000031 472.000031 47.000015, 525.000000`

and gets truncated to

`kick -sl -dw -dp -rg 433 472 47 525`

Note that in the upcoming release v.1.1 RGBA will be the only visible channel. 

#### Development History

_lightsPreview_ v. 1.0 was developed over a period of 9 weeks (03/03 - 13/05 2014) for [BlueBolt](http://www.blue-bolt.com/).