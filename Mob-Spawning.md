 Mobs can be spawned using signs in schematics. There are two types of signs.  
`[mythicmob]` - Spawns a Mythical Mob  
`[mob]` - Spawns a vanilla mob.  
Each sign has two lines. The first line is the type of sign. The second is the mob name.  
```
[mob]
zombie
```
Mythical Mobs are very similar:
```
[mythicmob]
{Mob Name}
```
You can also specify the level of the Mythical Mob:
```
[mythicmob]
{Mob Name}
{Mob Level}
```

**Note:** You must include the following in your mythic mobs config:
```yaml
DespawnByDefault: false
```

## Example Usage  
![](https://user-images.githubusercontent.com/8244729/61462431-ed0e1600-a972-11e9-8b61-aaf2a43ff626.jpg)
![](https://user-images.githubusercontent.com/8244729/61462433-eda6ac80-a972-11e9-904e-a90a39d28776.jpg)