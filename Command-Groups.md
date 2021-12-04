Command groups are a way to execute commands when a structure spawns. You can create a command group in the `signcommands.yml` file within the CustomStructures folder.
# Command Groups Configuration
```yml
SaySomething:
  - "say Sign coordinate: <x>,<y>,<z>"
  - "say Structure coordinate one: <structX1>,<structY1>,<structZ1>"
  - "say Structure coordinate two: <structX2>,<structY2>,<structZ2>"
```
The `SaySomething` is the name of the command group. The list below it has the commands that the console will execute when the structure spawns.

## Placeholders
You can put placeholders into the commands:
```
<x>          -- The x location of the sign. 
<y>          -- The y location of the sign.
<z>          -- The z location of the sign.
<structX1>   -- The x1 location of the structure.
<structY1>   -- The y1 location of the structure.
<structZ1>   -- The z1 location of the structure.
<structX2>   -- The x2 location of the structure.
<structY2>   -- The y2 location of the structure.
<structZ2>   -- The z2 location of the structure.
```

# Adding a Command Group to a Structure
Put down a sign anywhere within the structure that has `[command]` on the first line and the command group name on the second line.
```
[command]
<group_name>
```
Example:
```
[command]
SaySomething
```