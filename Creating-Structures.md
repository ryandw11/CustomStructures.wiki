Structures are created within the config file. Here is an example structure.
```yml
    demo:
        #The schematic file. Make sure to include the .schem
        Schematic: 'ye.schem'
        #What biome this a schematic can spawn in. Change to all for all.
        Biome: 'all'
        #The chance option
        Chance:
            #The number that can be picked out of 1000. So if 1 is picked than it spawns.
            Number: 1
            #The number that the ratio is out off.
            OutOf: 10
        #If the structure can spawn in all worlds.
        AllWorlds: true
        #The y cord the structure will spawn on. Use -1 if you want it to be on the surface.
        SpawnY: '6'
        #If you want air to be placed. True is air will be placed. False is air won't be placed.
        PlaceAir: true
        #If you want the sturcuture to spawn in water or lava.
        spawnInLiquid: false
        #If the above is false then the worlds it can spawn in:
        AllowedWorlds:
            - world
        #If the structure should be randomly rotated.
        randomRotation: true
        #Whitelisted blocks that the structure can spawn on. Remove this list if you do not want a whitelist.
        whitelistSpawnBlocks:
            - Grass_block
            - Dirt
            - Stone
            - air
        LootTables:
            lootTable: 5
```
### Schematic Option
```yml
Schematic: `schematic.schem'
```
This tells the plugin what schematic to use. Make sure it is inside of the schematics folder.
### Biome
```yml
Biome: 'all'
Biome: 'BEACH'
Biome: 'BEACH,BIRCH_FOREST'
```
Tells the schematic where it can spawn. Get the list of biomes here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html
### Chance
```yml
Chance:
      Number: 1
      OutOf: 10
```
`Number:` is the number that is picked and `OutOf` is the max chance number. So there is a 1/10 or 10% chance of the schematic spawning. Note: 10% is a high chance. A good outof value is 1000.
### Worlds
```yml
AllWorlds: true

AllowedWorlds:
     - world
```
`AllWorlds` is if the schematic should spawn in all worlds. If set to false than `AllowedWorlds` is the list of worlds it is allowed to spawn in.

### Spawn Y
`SpawnY` is the setting to where the schematic spawns on the y-axis. There are several options as shown below.
```yml
SpawnY: top
SpawnY: 30
SpawnY: +5
SpawnY: -5
SpawnY: [25-30]
SpawnY: +[2-5]
SpawnY: -[2-5]
```
`SpawnY: top` - Spawns the structure on the ground.  
`SpawnY: 30` - Spawns the structure at a Y of 30.  
`SpawnY: +5` - Spawns the structure 5 blocks above the ground.  
`SpawnY: -5` - Spawns the structure 5 blocks below the ground.  
`SpawnY: [25-30]` - Spawns the structure at a height between 25-30 (inclusive)  
`SpawnY: +[2-5]` - Spawns the structure 2 through 5 blocks above the ground (inclusive)  
`SpawnY: -[2-5]` - Spawns the structure 2 through 5 blocks below the ground (inclusive)
### Air
```yml
PlaceAir: true
```
If air blocks are placed with the structure.
### Spawn In Liquid
```yml
spawnInLiquid: false
```
If the structure can spawn in water or lava.
### Random Rotation
```yml
randomRotation: true
```
If the structure is randomly rotated. (Picks between 0, 90, 180, and 270 degrees)  
**Notice:** This feature currently does not work with LootTables and Mob Spawning (including MythicalMobs)!

### Whitelist Spawn Blocks
```yml
whitelistSpawnBlocks:
  - Grass_block
  - Dirt
  - Stone
  - air
```
Whitelist blocks that the schematic can spawn on. Remove the list if you do not want any whitelist.

### Loot Tables
```yml
LootTables:
    lootTable: 5
```
`lootTable` is the name of the loot table file. `5` is the weight / how often it will be chosen out of all of the loot tables in the list.