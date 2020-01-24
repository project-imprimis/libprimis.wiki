Similarly to other Cube based engines, Imprimis' Tesseract engine supports a handful of useful materials which are only able to be placed in rectangular volumes (they take up the entire octree node that they occupy, unlike geometry which can be deformed).

### Air

Air is the name for the complete lack of materials. Using `/air` will clear all materials from a selection.

### Alpha

Alpha causes materials to be translucent, with an opacity determined by the surface's `valpha`.
Alpha is the only way to make non-rectangular shapes that have transparency, but is more expensive than glass material for simple windows.

### Clip

Clipping material causes air to act as an impenetrable wall for players. Bullets still pass through unscathed, but players will be cut off by an invisible barrier. Normal gameplay should never allow players to obviously run into clip barriers, but using clip to ensure players do not leave playable areas is advised if necessary.

### Noclip

Noclip material does the opposite of clipping material (unsurprisingly) and causes people to pass through otherwise obstructing geometry. Noclip can be useful to prevent collision with objects like low ceiling fixtures, but becomes immersion breaking quickly with too much use.

### Glass

The cheapest way to do transparent windows in the game, glass material is restricted, like all materials, to rectangular sections. Glass material uses environment mapping to look realistic, and therefore needs accompanying envmap entities to look as good as possible. While glass material itself does not clip players, it always comes with clipping material, making it impossible to pass through. Glass is also the only way to make flush windows with diagonal corners, as alpha materials cannot defined for volumes that are not rectangular prisms.

### Death

Death material (deathmat), placed by using `/death` with a set of cubes selected, allows for regions to kill all players who enter its midst. Deathmat is invisible, and as a result should be reserved only for areas already containing lava/water mat or at the bottom of a level.

### Lava

Lava, of which there are four variants (lava lava2 lava3 lava4), always comes with death material and as a result is an instantaneous kill whenever it is entered. Because lava is difficult to light efficiently with point lights, it is advised to keep areas of lava small if possible and be prudent about its lighting. Particularly of note is the need to turn off specular and shadowed lighting when attempting to light a diffuse source with point lights.

### Water

Water, of which there are four variants (water water2 water3 water4) is the only part of the game that utilizes screenspace reflection, and as a result is significantly better looking than in Cube2 based games. The four variants of water allow placement of different kinds of water with different settings on the map if necessary.