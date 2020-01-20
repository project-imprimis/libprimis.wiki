Tesseract seperates its levels into recursive cubes which can then be deformed to create some complex shapes. The benefit of octal trees lies mainly in the programming simplicity of having all points on a level defined as a member of an octal tree as opposed to a linked list of arbitrary points. Checks such as occlusion or collisions are also made simpler by the octree representation; however, the octree representation is a very anisotropic (dependent on choice of coordinate system) means of representing geometry and as a result arbitrary transformations are not possible, including arbitrary linear transformations like rotation and scaling.

## Gridpower

The size of an octree node is related to the gridpower by a power relation: a gridpower 7 cube is 2^7/2^3 = 2^4 = 16 times the size on edge (volume is 16^3 = 4096 times larger) than a cube of gridpower 3. The map scale is also defined in this way: a default map is a cube of size 2^10 (such that it is 1024 gridpower 0 units across on each edge). 

## Units on the Binary Tree

The size of a single gridpower 0 cube "cubit" is 1/8m on edge (12.5cm ~= 5")

A gridpower 1 cube is 1/4m on edge

A gridpower 2 cube is 1/2m on edge

A gridpower 3 cube is 1m on edge

A gridpower 4 cube is 2m on edge

The player is 2.5 meters tall

A gridpower 5 cube is 4m on edge

etc.

## Deforming cubes on the octree

Cubes can be deformed by moving their vertices in quantized units of one-eighth of the cube's overall dimensions. This allows for things like simple curvature to be done relatively easily to a reasonable level of detail, but does put finite limits on the amount of detail that curved level geometry can have. This problem is not solvable by smaller and smaller cube sizes; it is an artifact of the definition by which geometry is defined on the level.
Additionally, the cube deformation quantization requirement means that it is nontrivial to program automatic curve generation programs that can make geometric shapes better than humans can.

## Anisotropy

As mentioned, Tesseract's octree representation is highly coordinate system dependent. In most "polygon soup" engines, since positions are stored as vectors, it is fairly trivial to use rotation matrices or scaling matrices to change the position of the *coordinate system* with respect to the level geometry. This can be extended more locally to rotations of small in-level objects, which can be projected in any orientation from the global coordinate system. This freedom extends to scaling, which can likewise be represented by a fairly simple transformation on the object's vertices.

On the contrary, Tesseract's recursive subdivision method of geometry definition does not have these freedoms.
As the coordinate system is only kept self-similar when the grid axes align with themselves, only a subset of rotation and scaling operations can be done non-destructively. Rotation can be performed safely for rotations along the cardinal directions (90, 180, 270 degrees) and scaling can be carried out for scaling factors of 2^n (... 1/4, 1/2, 1 2 4...), where n is an integer (positive or negative) as long as the resulting scaled piece of octree geometry does not "run out" of either map space or smaller octree nodes (can't scale a gridpower 0 cube down). For these reasons, level design on the Tesseract engine needs to be of the correct scale from the beginning, as scaling is a lossy, manual task to carry out to non-integer powers of 2.