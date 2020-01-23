The Tesseract engine allows for the creation of dynamic point sources of light. These light entities have five attributes:

#### Radius

The farthest distance to which the light can illuminate. Larger radius lights are more expensive because of their greater shadow map requirements

#### Red

The red component of the light's emission. 
255 is nominally fullbright, but values higher than this are possible.

#### Green

The green component of the light's emission.
255 is nominally fullbright, but values higher than this are possible.

#### Blue

The blue component of the light's emission.
255 is nominally fullbright, but values higher than this are possible.

#### Flags

1: no shadow: light illuminates surfaces which would otherwise be shadowed by other surfaces
2: static: objects like players that are moving do not cast shadows
4: volumetric: light illuminates the air within its radius
8: no specular: specular highlights are not rendered

Passing a value from between 1 and 15 adds modifications to the light's properties equal to the flags which comprise it: e.g. 11 = 8 + 2 + 1 = no specular + no shadow + static

#### Usage

Use lights to illuminate or accent areas to provide greater depth to a scene. However, unlike in static engines like Cube 2, Tesseract performance is highly dependent on the number of light entities currently being rendered, as they are rendered in real time. However, lights that are either flagged static or have no moving objects in their radii do not recalculate their shadow maps every frame, saving performance when possible. For this reason, performance can scale with the number of players on a map significantly.