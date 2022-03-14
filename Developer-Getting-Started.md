MiniPlaceholders is a plugin that allows you to register global placeholders based on Adventure Components to be used in other plugin instances.

Requires Paper 1.18.2 and higher, and Velocity 3.1.2 and higher

To continue, you first need knowledge of [MiniMessage](https://docs.adventure.kyori.net/minimessage/index.html)

**Remember not to shade or relocate MiniMessage, as the platforms on which MiniPlaceholders run already have MiniMessage built in**

### Repository
#### Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

#### Gradle
```kotlin
repositories {
  maven("https://jitpack.io")
}
```

### Dependency
#### Maven
```xml
<dependency>
    <groupId>com.github.4drian3d.MiniPlaceholders</groupId>
    <artifactId>miniplaceholders-api</artifactId>
    <version>1.0.0</version>
</dependency>
```

#### Gradle
```kotlin
dependencies {
    implementation("com.github.4drian3d.MiniPlaceholders:miniplaceholders-api:1.0.0")
}
```