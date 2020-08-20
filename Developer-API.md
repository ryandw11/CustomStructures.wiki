# Using Maven/Gradle
## Maven
```xml
<repositories>
    <repository>
        <id>Ryandw11 Repo</id>
        <url>https://repo.ryandw11.com/repository/Spigot-Plugins/</url>
    </repository>
</repositories>
```
```xml
<dependency>
  <groupId>com.ryandw11</groupId>
  <artifactId>CustomStructures</artifactId>
  <version>1.5.2</version>
</dependency>
```

## Gradle
```gradle
repositories {
    maven { url 'https://repo.ryandw11.com/repository/Spigot-Plugins/' }
}
```
```gradle
dependencies {
    implementation 'com.ryandw11:CustomStructures:1.5.2'
}
```

# Documentation
Check out the JavaDocs here: https://ryandw11.github.io/CustomStructures/