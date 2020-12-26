## Why are Mythic Mobs are not spawning?
Please ensure that you spelt the name of your mob correctly on the sign. Please also make sure you have the following in the mythic mob config:
```yaml
DespawnByDefault: false
```

## My structure will not spawn after changing the SpawnY value.
If you have SpawnY set to something like `+5` please ensure that you have single quotes (') around it.
```yml
SpawnY: '+5'
```

## My structure does not appear in the /cstruct list
This is likely due to an error in the configuration of the structure. Please check the console logs for the reason why the structure is not enabled.  

## 