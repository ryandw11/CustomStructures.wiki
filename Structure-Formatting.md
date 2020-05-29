### Temporary Notice::
This wiki has been updated for future version 1.5.  
# Getting Started
As of version 1.5 all structure have their own file. When the plugin is first loaded a demo schematic and structure file is added to the plugin folder.  
The demo schematic can be found at `~/customstructures/schematics/demo.schem`^  
The demo structure can be found at `~/customstructures/structures/demo.yml`^  
^ `~` is assumed to be the plugin folder in the file path.  
  
First take a look at the structures folder and the `demo.yml` file inside of it. That file shows the complete structure file format including every feature there is. Some of the features included are optional and are not required to be stated in the file.
```yml
schematic: 'demo.schem'

Chance:
  Number: 1
  OutOf: 500

StructureLocation:
  Worlds:
    - world
  SpawnY: top
  Biome: 'all'

StructureProperties:
  PlaceAir: true
  randomRotation: false
  ignorePlants: true
  spawnInWater: true
  spawnInLavaLakes: true

StructureLimitations:
  whitelistSpawnBlocks:
    - GRASS_BLOCK
    - Dirt
    - Stone
    - air

  BlockLevelLimit:
    mode: flat
    cornerOne:
      x: 5
      z: 5
    cornerTwo:
      x: -5
      z: -5

#List of lootTables for this Schematic, name and weight
#Weight determines how often it will be chosen out of all the entries in the list.
LootTables:
  lootTable: 5
```

## Important Features
One of the important features is at the top of the file:
```yml
schematic: 'demo.schem'
```
This tells the plugin what schematic to use! Schematics are to be put in the `customstructures/schematics` folder. As stated above, when the plugin is first loaded a test schematic is put inside of there. [To add your own schematics check out this page!](Creating-Schematics)  
  
The structure file is split into the following sections:
 - Chance
 - StructureLocation
 - StructureProperties
 - StructureLimitations
 - LootTables  
Each of these sections handle different parts of the structure. Some sections also have sub-sections.  
Below is a guide to all of the options that can be chosen for a structure.
# Structure File Guide
## Schematic
```yml
schematic: 'demo.schem'
```
This tells the plugin what schematic to use! Schematics are to be put in the `customstructures/schematics` folder. As stated above, when the plugin is first loaded a test schematic is put inside of there. [To add your own schematics check out this page!](Creating-Schematics)  

## Chance 
```yml
Chance:
  Number: 1
  OutOf: 100
```
> Required: Yes
#### Number
```yml
Number: 1
```
> Required: Yes  
> Value: A number  
> Examples:  
> `Number: 1`  
  
This is the top number of the spawn rate fraction.  
#### OutOf
```yml
OutOf: 500
```
> Required: Yes  
> Value: A number  
> Examples:  
> `OutOf: 500`  
  
This is the bottom number of the spawn rate fraction. 
## StructureLocation
```yml
StructureLocation:
  Worlds:
    - world
  SpawnY: top
  Biome: 'all'
```
> Required: Yes
### Worlds
```yml
Worlds:
  - world
```
> Required: No  
> Value: A list containing world names  
> Default Value: All Worlds  
  
Whitelist structures to spawn in certain worlds.
### SpawnY
```yml
SpawnY: top
```
> Required: Yes  
> Value: Several Possible Combinations  
  
This controls the Y level the structure spawns at. There are several things that can go here:
#### top
`SpawnY: top`  
This tells the plugin to spawn the structure at ground level.
#### oceanfloor
`SpawnY: ocean_floor`
This tells the plugin to spawn the structure at the floor of the ocean.  
#### Number
`SpawnY: 10`  
This tells the plugin to spawn the structure at the Y-Vale of 10.
#### +num
`SpawnY: +10`  
This tells the plugin to spawn the structure 10 blocks above the ground.  
#### -num
`SpawnY: -10`  
This tells the plugin to spawn the structure 10 blocks below the ground.  
#### [num-num]
`SpawnY: [20-30]`  
This tells the plugin to spawn the structure at a Y-Value between 20 and 30.  
#### +[num-num]
`SpawnY: +[3-5]`  
This tells the plugin to spawn the structure between 3 to 5 blocks above the ground.