**Name:** This is a unique name for the structure. It should generally be whatever the schematic's file name is without the extension.

**Schematic:** This is the name of the schematic file. It should be suffixed with the .schematic extension, but this is not necessary.

**canBeThemed:** True/False whether or not this structure can have certain blocks selectively replaced based on biome (eg: Replacing dirt with sand in the desert).

**canBeThemed:** 0-100 base level chance for this structure to be considered for spawning. This is a global configuration setting that is calculated before any of the remaining options below.

**limitPerDimension:** 0-n limit of how many times this structure can be randomly spawned in a single dimension (including Space/system dimensions).

**limitPerDimension:** 0-n limit of how many times this structure can be randomly spawned in a single system (includes Space/system dimension as well as all planet dimensions).

**limitPerGalaxy:** 0-n limit of how many times this structure can be randomly spawned in a single galaxy (includes all space/system dimensions and planet dimensions in the galaxy. Note this applies to the Galactic Void in Each cluster also, which is treated as a galaxy.

**limitPerCluster:** 0-n limit of how many times this structure can be randomly spawned in a single cluster (Including all system/planet/moon dimensions within.

**minDistanceBetween:** 0-n for the minimum distance this structure will spawn from another randomly generated structure.

**minDistanceBetweenSameType:** for the the minimum distance this structure will spawn from another randomly generated structure that shares the same schematic file.

**requiresAtmosphere:** True/False whether or not this structure can spawn in any area with no atmosphere... eg a planet without an atmosphere, or in space.

**spawnsInEmptySpace:** True/False whether or not this structure can spawn in empty space, not in orbit of any planet/star/moon.

**varianceToleranceOnSurface:** Default: 3, This is the number of blocks that the XZ surface area of the schematic can vary before the area will be disregarded for this structure during generation. 

**offsetYaxisOnSurface:** Default: 0, This is the number of blocks that this schematic will be bumped up/down during generation on the surface of a world.

**waterToleranceOnSolidSurface:** Default: 35, This is the % of the XZ surface area that if liquid, will fail the generation.

**minGravity:** Default: 0.0, This is the minimum gravity on a world that will be considered for generation. Lower than this value will result in generation failing. (Note: Gravity is from 0.0 to 1.0, with most moons under <0.5).

**maxGravity:** Default: 1.0, This is the maximum gravity on a world that will be considered for generation. Higher than this value will result in generation failing. (Note: Gravity is from 0.0 to 1.0, with most moons under <0.5).

**spawnsAtPosition:** This will be a static list of positions in the universe this NPC WILL spawn. **To be added.**

**spawnsDeepUndergroundOn:** This is a list of each celestial type and a chance value (0-100) for this to spawn.

**spawnsNearSurfaceOn:** This is a list of each celestial type and a chance value (0-100) for this to spawn.

**spawnsOnBottomOfSurfaceLiquidsOn:** This is a list of each celestial type and a chance value (0-100) for this to spawn.

**spawnsInSurfaceLiquidsOn:** This is a list of each celestial type and a chance value (0-100) for this to spawn.

**spawnsOnLiquidSurfaceOf:** This is a list of each celestial type and a chance value (0-100) for this to spawn.

**spawnsOnSolidSurfaceOf:** This is a list of each celestial type and a chance value (0-100) for this to spawn.

**spawnsInAirOn:** This is a list of each celestial type and a chance value (0-100) for this to spawn.

**spawnsOrbiting:** This is a list of each celestial type and a chance value (0-100) for this to spawn.

**damageLevelChance:** This is a list of each Spawn position type mapped to each Structure Damage Level and a chance value (0-100) for this to spawn.

**spawnsInBiomes:** This is a list of each biome type mapped to a chance value (0-100) for this to spawn.
