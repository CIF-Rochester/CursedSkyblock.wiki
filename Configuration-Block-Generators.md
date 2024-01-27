# Configuring Formations
The config to change block formations is 'formations.txt'. Opening it, you will see the default settings that Cursed Skyblock has implemented. I will explain all the values here.


| Name  | Type | Default | Options | Description |
| ----- | ---- | ------- | ------- | ------------------------------------- |
| replaced | NamespacedKey | "minecraft:cobblestone" | Any vanilla or modded block id | The block that this formation replaces |
| shutOffBlock | NamespacedKey | "minecraft:packed_ice" | Any vanilla or modded block id | When this block is present, the formation will not activate |
| shutOffBlockFace | BlockFace | "DOWN" | "UP","DOWN","NORTH","SOUTH","EAST","WEST" | The block face to check for the shut off block |