CustomStructures provides a robust API allowing developers to support CustomStructures features. Server developers can also use the API to modify the functionality of the plugin to better suite their needs.  
  
[Checkout the JavaDoc here.](https://ryandw11.github.io/CustomStructures/)

**Major API Features:**
- [Custom Structure Addon]()
- [Bottom Fill Implementation]()
- [Custom Structure Signs]()
- [Custom Loot Tables or Loot Items]()
  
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
## Accessing Structures

## Persistent Structure Storage
When enabled by the server owner, CustomStructures keeps track of all structures that are spawned in a SQLite database. This database is used by the `/cstruct nearby` command. Plugins can access this database through the [`StructureDatabaseHandler`](). The structure database handler can be accessed through the [`StructureHandler`]().  
  
The way the `StructureDatabaseHandler` is that you send a request to it, and it will process it asynchronously, returning the data in a CompletableFuture. The following requests are available:
- `getStructure(Location)`
- `findNearby(NearbyStructureRequest)`
- `getStructureLocations(Structure)`

Example:
```java
public class Example {
    public void PrintStructuresWithXBlocks(Player player, int limit, int distance) {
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