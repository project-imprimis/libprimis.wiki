Tesseract, by virtue of its system wherein the level is recursively divided into cubical volumes, has a relatively simple time performing occlusion checks on the level.

Unlike vanilla Tesseract or Cube/Cube2 based games, Imprimis no longer supports precomputed PVS (potentially visible set), as any GPUs that do not support hardware occlusion are not remotely adequate to run the game anyways.

## What is Occlusion?

Occlusion is the act of the game removing faces which have no use to the camera's view of the final image. While there is distance-based occlusion in open-world engines (think Skyrim), with the size of levels in Imprimis this extra step has not been taken. In Imprimis, only faces explicitly not visible are occluded and removed from the scene so that they do not waste performance.

## Achieving Good Occlusion

To achieve good occlusion on a level, it is important not to allow any one area to view too much of the rest of the level. In some circumstances, this performance deficit can be fixed by copious global lighting (such as sunlight) but this is not a panacea and still should be avoided if possible.

A useful utility while ingame is to disable outline depth testing with `dtoutline 0`. With this enabled, the edit outlines will no longer check if they are the nearest to the camera, and all unoccluded faces will be seen onscreen.