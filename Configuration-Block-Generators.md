# Configuring Formations
The config to change block formations is 'formations.txt'. Opening it, you will see the default settings that Cursed Skyblock has implemented. I will explain all the values here.


| Name  | Type | Default | Options | Description |
| ----- | ---- | ------- | ------- | ----------- |
| replaced | NamespacedKey | "minecraft:cobblestone" | Any vanilla or modded block id | The block that this formation replaces |
| shutOffBlock | NamespacedKey | "minecraft:packed_ice" | Any vanilla or modded block id | When this block is present, the formation will not activate |
| shutOffBlockFace | BlockFace | "DOWN" | "UP","DOWN","NORTH","SOUTH","EAST","WEST" | The block face to check for the shut off block |
| replacements | Array of [Weighted NamespacedKeys](https://github.com/CIF-Rochester/CursedSkyblock/wiki/Weighted-NamespacedKeys) | Empty | Any number of [Weighted NamespacedKeys](https://github.com/CIF-Rochester/CursedSkyblock/wiki/Weighted-NamespacedKeys) corresponding to block ids | Determines the blocks to replace the replaced block with. A higher weight means the block will spawn more often | 
| minY | Integer | -2147483648 | Any Integer | The minimum y level that the formation is active (inclusive) |
| maxY | Integer | -2147483648 | Any Integer | The maximum y level that the formation is active (inclusive) |
| biomes | Array of NamespacedKeys | Empty | Any number of vanilla or modded biome ids | The biomes where the formation is active |
| biomeMatcher | Matcher | ANY | ANY, EXCEPT, ONLY | Modifies the active biomes list depending on matcher used |
| dimensions | Arrays of Integers | Empty | Any number of vanilla or modded dimension integer ids | The dimensions where the formation is active |
| dimensionMatcher | [Matcher](https://github.com/CIF-Rochester/CursedSkyblock/wiki/Configuration-Type-Matcher) | ANY | ANY, EXCEPT, ONLY | Modifies the active dimensions list depending on matcher used |