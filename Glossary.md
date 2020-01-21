## Rendering

#### alpha (channel)

In picture storage formats, a fourth channel (aside from the red, green, blue channels for color) is called alpha and stores the transparency of the image. Normal maps in Tesseract can contain an alpha channel to encode parallax information.

#### deferred rendering

A type of rendering pipeline wherein particular physics are calculated and written to individual g-buffers and then composited into the final scene at the end. Deferred renderers can support large numbers of dynamic lights and overcome many of the limiting issues with forward renderers, but at the cost of using a large amount of memory and memory bandwidth for its many g-buffer textures.

#### diffuse

The component of reflection which does not obey the law of reflection; the incoming rays on a diffuse surface have no bearing on the exiting rays' direction. Snow is nearly perfectly diffuse, and many organic substances are nearly entirely diffusely reflecting (like wood, dirt, cloth, and concrete).

#### diffuse map

An encoding of the light-source-direction independent component of a surface. This includes the color information of the texture, and therefore this map is essentially a photograph of the surface in question under completely flat lighting.

#### forward rendering

A type of rendering wherein the rendered scene is built up entirely on a single buffer; this saves a large amount of memory bandwidth and space. Many older static 3D engines are forward renderers, including Sauerbraten.

#### normal

A vector pointing perpendicular to a surface. A normal vector is essential in calculating the physics of light bouncing off of a rendered surface.

#### normal mapping

A technique for storing high resolution normal vector information for a surface as three channels in a standard image format. Normal maps allow for approximation of an object's optical properties without an excessive number of polygons.
 
#### octree

A means of seperating objects into recursive nodes with eight members each; a three-dimensional analog of the binary tree, where each parent node has two children.

#### rasterization

The process of turning a representation of an object in vector space to one in a discrete raster image, such as that which a screen presents (a raster image is comprised of a grid of rectangular elements).

#### rendering

The process of turning a computer-friendly representation of objects into viewable ones on a screen. While the term probably shares its origin with the "artist's rendition", in many ways 3D rendering is closer to the task of boiling dead animals to make useful products in its dirtiness and messiness.

#### rendering equation

The mathematical equation which characterizes the optical properties of a point on a surface in a rendering context. It assumes conservation of energy and relies on the properties of the material and incoming light to characterize a point's emission of light. Explicitly solving the rendering equation is very expensive (and often does not have a closed-form solution) and as a result most of 3D rendering is devoted to finding approximations to this equation that are less computationally expensive. 

#### screenspace

Screenspace effects are those which do not rely on the definition of the geometry making up the level, just the camera-dependent view of them that the renderer has already rasterized. Screenspace effects have to usually cheat to approximate the physics they attempt to capture, but are usually much faster than doing things "the right way".

#### solid angle

The three dimensional extension to standard angles, solid angle is a measure of the field of view an object covers. Solid angle is measured in steradians, and one steradian is defined as the projected size of an object with area r^2 at a distance r from an observer.

#### specular reflection

Reflections which obey the *law of reflection* on a large scale. The law of reflection states that reflected light has the same angle of inclination as the incident ray, and as a result allows for cohesive images to form from incident light. Mirrors, for example, are nearly perfect specular reflectors; fresh snow is a nearly perfect diffuse reflector by contrast.

#### specular mapping

A technique for storing detail specular intensity information for a surface using a single-channel height map. This single channel is usually stored as a grayscale image file.

#### parallax

The effect by which objects at different depths from the observer have different apparent rates of motion compared to their actual movement speed. An extreme example of parallax is seen in fast moving distant objects like aircraft which have low apparent movement despite moving at hundreds of kilometers an hour. Parallax simulations increase the apparent depth of objects with low geometric detail (parallax is already accounted for in the projection of polygons onto the screen).

#### parallax mapping

A technique for storing detailed parallax information of a surface using a single-channel height map. This single channel can either be included in the normal map file as an alpha channel or as a seperate grayscale image file.