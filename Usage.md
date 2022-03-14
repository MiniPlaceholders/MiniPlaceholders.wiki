## Expansion Creation

To create an Expansion, you must create an Expansion.Builder

```JAVA
Expansion.Builder builder = Expansion.builder("example");
```

The `Expansion#builder` method receives a String argument, this will be the name of the expansion, which will be used to name the placeholders, for example: `<example_name>`, `<example_online_players>`, etc

## Placeholders Creation

In each placeholder registration method you are provided with [ArgumentQueue](https://jd.adventure.kyori.net/text-minimessage/4.10.1/net/kyori/adventure/text/minimessage/tag/resolver/ArgumentQueue.html) and [Context](https://jd.adventure.kyori.net/text-minimessage/4.10.1/net/kyori/adventure/text/minimessage/Context.html) arguments that come from [MiniMessage](https://docs.adventure.kyori.net/minimessage/api.html#handling-arguments). This is so that you can make powerful placeholders that support arguments

### Global Placeholder

In MiniPlaceholders you can create global placeholders, which can be called without the need for an Audience argument

```JAVA
builder.globalPlaceholder("online_players", (queue, ctx) -> {

});
```



### Audience Placeholder


```JAVA
builder.relationalPlaceholder("player_name", (audience, queue, ctx) -> {

});
```

### Relational Placeholder


```JAVA
builder.globalPlaceholder("are_enemies", (audience, otherAudience, queue, ctx) -> {

});
```

### Filters

```JAVA
builder.filter(Player.class);
```

```JAVA
builder.filter(aud -> aud instanceof Player && aud instanceof Identified);
```

### Expansion Usage

### Expansion Registration

