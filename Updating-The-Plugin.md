Updating Custom Structures is an easy process. All you need to do is download the new version and replace the old jar with the new jar!  
Sometimes, major configuration updates occur that requires the plugin to go through and update your configuration formats. The plugin will attempt to do that for you! To see guides on these major updates look below. Please check the compatibility updates to see what versions you need to update.
# Compatibility Table
<html>
<table>
<thead>
<tr>
<th>configversion</th>
<th>Numerical Version Range</th>
</tr>
</thead>
<tbody>
<tr>
<td>6</td>
<td>1.5.6+ <b>(current)</b></td>
</tr>
<tr>
<td>5</td>
<td>1.5-1.5.5</td>
</tr>
<tr>
<td>4</td>
<td>1.4.2-1.5</td>
</tr>
<tr>
<td>< 3</td>
<td>< 1.4.1 <b>(Must Reinstall Plugin)</b></td>
</tr>
</tbody>
</table>
</html>
  
If you have an outdated version of the plugin you can look above and see what version require an update of the configuration files. Your `configversion` can also be found in the `config.yml` of the plugin. (Never edit the `configversion` or else the plugin will not work).  
  
Each config version can be automatically updated by the one above it (except version 3 or lower). For example: If you have the configversion 4, than any plugin version in the configversion 5 category will automatically update the version of the plugin. Trying to update a configversion 4 with configversion 6 will not work!
# Updating from 1.5.5 to 1.5.6
There has been a slight update to the way loot tables are handled. The auto updater should automatically update the plugin and the configuration file after installing the plugin.
1. Make a backup (copy) of the `CustomStructures` folder.
2. Download the new version from spigot and put it in the plugin folder.  
3. Start the server.
4. If everything worked you should see the following messages:
```
[Server thread/INFO]: [CustomStructures] Enabling CustomStructures v1.5.6
[Server thread/INFO]: [CustomStructures] An older version of the plugin has been detected!
[Server thread/INFO]: [CustomStructures] Automatically converting old format into the new one.
[Server thread/INFO]: [CustomStructures] Updating loot tables.
[Server thread/INFO]: [CustomStructures] Successfully updated n structures!
```
Where `n` is the number of structures that were updated.  
  
After that the plugin update is complete and you can start using the plugin as normal again.

**Important Note:** The plugin will update **all** structure configuration files within the `structures` folder whether they are active or not. Please remove all broken or invalid structure configuration files from that folder before attempting the update.
# Updating from 1.4 to 1.5
**Note: As of 1.5.6 the auto updater has been remove for `configversion 4`. Please use 1.5.5 to update your structures before trying to update to 1.5.6!**  
  
A lot has changed from 1.4 to 1.5. The way structures are configured are completely different!  
[For more information regarding the format changes click here.](https://github.com/ryandw11/CustomStructures/wiki/Structure-Formatting)  
  
Unlike previous versions of the plugin, 1.5 contains an automatic converter. The converter will run the moment you start the server with the new `CustomStructures.jar` file installed.

## 1) Installing the new Plugin
First stop the server.   
Then go [here](https://www.spigotmc.org/resources/custom-structures.38249/) to download the latest version of the plugin.

## 2) The Conversion Process
After doing step one, start the server back up again.  
During the starting process you should see the following output from the console:
```
[Server thread/INFO]: [CustomStructures] Enabling CustomStructures v1.5
[Server thread/INFO]: [CustomStructures] An older version of the plugin has been detected!
[Server thread/INFO]: [CustomStructures] Automatically converting old format into the new one.
```
Before any converting is done, the plugin will create a backup of your config called `config.yml.backup`.  
That file is a copy of the original config, that way if an error occurs your structures are safe.  
  
If an error occurs create an [issue here on github](https://github.com/ryandw11/CustomStructures/issues) and copy and paste the output given from the plugin when in debug mode. (To enable debug mode set `debug: false` to `debug: true` in the config.yml.)  

When the process is done you should see the following output in the console:
```
[Server thread/INFO]: [CustomStructures] Successfully converted 3 structures to the new format!
```
Followed by the normal startup log.

## 3) Ensuring the Conversion was Successful.
It is a good idea to go back through and ensure everything is configured the way you want it to be.  
## Important Conversion Notes
 1) The plugin does not convert the `useOceanFloor` property in the `Ocean_Properties`. You must enable that yourself after the conversion by setting `SpawnY` in the `StructureLocation` properties to `ocean_floor`. Example: `SpawnY: ocean_floor`  
 2) `spawnInLiquid` only translates to the `StructureProperties.spawnInWater` property.  
 3) If you have all of the worlds enabled the plugin will convert that to `Worlds: []` in StructureLocation. That is perfectly valid and will achieve the same effect. You can remove it if you wish to.
 4) A LootTable values will be changed to decimal values, that is also ok. Example `lootTable: 5.0`
 5) The config file will have no spacing after the conversion. The `configversion: 5` should never be changed.
 6) New features are not auto generated by the plugin. You must add in new features yourself.