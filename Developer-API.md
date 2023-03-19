CustomStructures provides a robust API allowing developers to support CustomStructures features. Server developers can also use the API to modify the functionality of the plugin to better suite their needs.  
  
[Checkout the JavaDoc here.](https://ryandw11.github.io/CustomStructures/)

**Major API Features:**
- [Custom Structure Addon](Custom-Structure-Addons)
- [Bottom Fill Implementation](Bottom-Fill-Implementations)
- [Custom Structure Signs](Structure-Configuration-Signs)
- [Custom Loot Tables or Loot Items](Custom-Loot-Tables-and-Loot-Items)
  
# Adding as a Dependency
You can use Maven or Gradle to add CustomStructures as a dependency to access its API.  
![Maven Version](https://www.ryandw11.com/api/repo-badge/maven-releases/com.ryandw11/CustomStructures)
## Maven
First add my repository:
```xml
<repositories>
    <repository>
        <id>Ryandw11 Repo</id>
        <url>https://repo.ryandw11.com/repository/maven-releases/</url>
    </repository>
</repositories>
```
Then add the dependency:
```xml
<dependency>
  <groupId>com.ryandw11</groupId>
  <artifactId>CustomStructures</artifactId>
  <version>1.9.0</version>
  <scope>provided</scope>
</dependency>
```

## Gradle
First add my repository:
```gradle
repositories {
    maven { url 'https://repo.ryandw11.com/repository/maven-releases/' }
}
```
Then add the dependency:
```gradle
dependencies {
    implementation 'com.ryandw11:CustomStructures:1.9.0'
}
```

# Generic API Features
The base way to access CustomStructures' many API features is through the [`CustomStructuresAPI`](https://ryandw11.github.io/CustomStructures/com/ryandw11/structure/api/CustomStructuresAPI.html) class. You can obtain many of the important handlers and register a Custom Addon.  
```java
CustomStructuresAPI customStructuresAPI = new CustomStructuresAPI();
StructureHandler structureHandler = customStructuresAPI.getStructureHandler();
```
  
If you want to access more features than the API class offers, you can also access all plugin handlers from the main [`CustomStructures`](https://ryandw11.github.io/CustomStructures/com/ryandw11/structure/CustomStructures.html) class.  
```java
CustomStructures customStructures = CustomStructures.getInstance();
StructureHandler structureHandler = customStructures.getStructureHandler();
```
  
  
CustomStructures allows plugins to extend CustomStructures' functionality by registering itself as an addon.  
[See the main wiki page here.](Custom-Structure-Addons)
## Accessing Structures
A common way to use the API is to access a structure. All structures can be accessed through the [`StructureHandler`](https://ryandw11.github.io/CustomStructures/com/ryandw11/structure/structure/StructureHandler.html). The `StructureHandler` class contains methods the following methods:
- `getStructure(String)`
- `getStructures()`
- `getStructureNames()`
  
You can use these methods to obtain a list of or a specific [`Structure`](https://ryandw11.github.io/CustomStructures/com/ryandw11/structure/structure/Structure.html). The `Structure` class is read-only and contains the properties of the structure. It is important not to save a persistent instance of a structure class since the object can be invalidated after a plugin reload. The properties of a Structure are stored in the same way they are presented in the structure configuration file.

### Obtaining a Property
```java
    public boolean canSpawnInBiome(String structureName, Biome biome) {
        CustomStructuresAPI customStructuresAPI = new CustomStructuresAPI();
        Structure structure = customStructuresAPI.getStructureHandler().getStructure(structureName);

        StructureLocation structureLocation = structure.getStructureLocation();
        return structureLocation.hasBiome(biome);
    }
```
### Spawning a Structure
You can spawn a structure using the `#spawn()` method.
```java
CustomStructuresAPI customStructuresAPI = new CustomStructuresAPI();
Structure structure = customStructuresAPI.getStructureHandler().getStructure("MyStructure");
structure.spawn(loc);
```
## Creating Structures
The [`StructureBuilder`](https://ryandw11.github.io/CustomStructures/com/ryandw11/structure/structure/StructureBuilder.html) class is used to create a Structure programmatically.
## Persistent Structure Storage
When enabled by the server owner, CustomStructures keeps track of all structures that are spawned in a SQLite database. This database is used by the `/cstruct nearby` command. Plugins can access this database through the [`StructureDatabaseHandler`](https://ryandw11.github.io/CustomStructures/com/ryandw11/structure/io/StructureDatabaseHandler.html). The structure database handler can be accessed through the [`StructureHandler`](https://ryandw11.github.io/CustomStructures/com/ryandw11/structure/structure/StructureHandler.html#getStructureDatabaseHandler()).  
  
The way the `StructureDatabaseHandler` is that you send a request to it, and it will process it asynchronously, returning the data in a CompletableFuture. The following requests are available:
- `getStructure(Location)`
- `findNearby(NearbyStructureRequest)`
- `getStructureLocations(Structure)`

Example:
```java
public class Example {
    public void printStructuresWithXBlocks(Player player, int limit, int distance) {
        CustomStructuresAPI csAPI = new CustomStructuresAPI();
        StructureDatabaseHandler structDbHandler = csAPI.getStructureHandler().getStructureDatabaseHandler().orElseThrow();

        NearbyStructuresRequest request = new NearbyStructuresRequest(player.getLocation(), limit);
        structDbHandler.findNearby(request).thenAccept( response -> {
            response.getResponse().stream()
                    .filter(container -> container.getDistance() < distance)
                    .map(container -> container.getLocation())
                    .forEach(location -> player.sendMessage(String.format("%sFound Structure: (%d, %d, %d)",
                            ChatColor.GREEN,
                            location.getBlockX(),
                            location.getBlockY(),
                            location.getBlockZ())
                    ));
        });
    }
}
```