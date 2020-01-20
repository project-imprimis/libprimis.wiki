Welcome to the imprimis wiki!

Imprimis is a Tesseract based team shooter which aims to provide focused, balanced team gameplay while also being easily modifiable for other gameplay types. As a result, Imprimis strives to be as well documented as possible such that the game can be forked and modified without input from the original developers.

## Game Design

Imprimis supports one team-based objective mode only. This is done to ensure that the released product is as easy to use and of as high a quality as can be done with the resources at hand, and to ensure that balance can be well optimized to a single type of game. For the rationale for the game design, see the [Design Document](https://github.com/molexted/imprimis/blob/master/doc/design.md).

## Renderer

The engine which Imprimis runs on is the Tesseract engine, a modern deferred shader rendering system which leans heavily on binary space partitioning to define its geometry. As Tesseract is not implemented with the same philosophies as other 3D engines, level building has to be done with awareness of how the engine functions.

[Occlusion](https://github.com/molexted/imprimis/wiki/Occlusion)

[The Octree](https://github.com/molexted/imprimis/wiki/The-Octree)

## Entities

Objects in the game which are not level geometry are defined as entities. This includes players, bots, sounds, lights, sounds, particles, and other objects.