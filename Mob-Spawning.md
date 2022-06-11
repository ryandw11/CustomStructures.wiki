 Mobs can be spawned using signs in schematics. There are two types of signs:
- `[mythicmob]` - Spawns a Mythical Mob  
- `[mob]` - Spawns a vanilla mob.  

## Mob Signs
Each mob sign has two required lines. They do the following:  
- The first line is the type of sign (`[mob]`). 
- The second is the mob name. [You can see the list of valid mob types here.](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)  
- The third, ___optional___, line is the number of mobs to spawn. This can be an integer (`4`), or a range (`[1;5]`).
With Mob Count:
```
[mob]
zombie
[3;5]
```

Without Mob Count:
```
[mob]
frog
```
## Mythical Mobs Signs
Each mythical mob sign has two required lines. They do the following:  
- The first line is the type of sign (`[mythicmob]`). 
- The second is the mob name.
- The third, ___optional___, line is the level of the mythical mob.  
- The fourth, ___optional___, line is the number of mobs to spawn. This can be an integer (`4`), or a range (`[1;5]`).
```
[mythicmob]
{Mob Name}
(level)
(number of mobs)
```
Example with number of mobs specified:
```
[mythicmob]
SkeletonBoss

2
```

**Note:** You must include the following in your mythic mobs config:
```yaml
DespawnByDefault: false
```

## Example Usage  
![](https://user-images.githubusercontent.com/8244729/61462431-ed0e1600-a972-11e9-8b61-aaf2a43ff626.jpg)
![](https://user-images.githubusercontent.com/8244729/61462433-eda6ac80-a972-11e9-904e-a90a39d28776.jpg)
![](https://img.ryandw11.com/raw/4aa7a9jw2.png)