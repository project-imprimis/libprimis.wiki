Ambient occlusion has *nothing* to do with geometry occlusion detailed in the [Occlusion](https://github.com/molexted/imprimis/wiki/Occlusion) page. It is an additional effect rendered onto the final scene.

# Motiviation

Ambient occlusion is an approximation to the Ω term in the rendering equation: the solid area of the integral which calculates the incident light. In the rendering equation, the solid angle Ω represents the field of view from a point on the surface of a visible object. This field of view is half a sphere for a flat surface, a quarter of a sphere for an inside corner intersection of e.g. a wall with another wall, and an eighth of a sphere for an intersection of three surfaces normal to each other (e.g. a wall, another wall, and a ceiling/floor). These reductions in FoV causes these areas to accept less light from their surroundings and therefore be seen as dimmer than equivalent points in areas less occluded by their surrounding geometry.

# Implementation

In Tesseract, the implemented form of AO is screenspace ambient occlusion (SSAO). SSAO uses the depth buffer to calculate regions where there is a high chance of there being a corner and selectively darkens areas proximate those regions. This is not a perfect method of doing AO, as understanding the actual geometry would allow for a much less error-prone algorithm, but for the general purpose of darkening corners the algorithm does a fairly competent job of being believable. The larger issue is actually not in the physicality (which is relatively undetectable to the average layman) but visual artifacts caused by the algorithm working only with screenspace information (making it camera position dependent).

