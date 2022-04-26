MiniPlaceholders is a plugin that allows you to register global placeholders based on Adventure Components to be used in other plugin instances.

Requires Paper 1.18.2 and higher, and Velocity 3.1.2 and higher

To continue, you first need knowledge of [MiniMessage](https://docs.adventure.kyori.net/minimessage/index.html)

To use MiniPlaceholders API, you need Java 11 at least

**Remember not to shade or relocate MiniMessage, as the platforms on which MiniPlaceholders run already have MiniMessage built in**

#### Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

```xml
<dependency>
    <groupId>com.github.4drian3d</groupId>
    <artifactId>MiniPlaceholders</artifactId>
    <version>1.0.1</version>
</dependency>
```

#### Gradle
```kotlin
repositories {
  maven("https://jitpack.io")
}
```

```kotlin
dependencies {
  compileOnly("com.github.4drian3d:MiniPlaceholders:1.1.1")
}
```
