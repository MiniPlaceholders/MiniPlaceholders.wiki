To create an Expansion, you must create an Expansion.Builder

```JAVA
Expansion.Builder builder = Expansion.builder("example");
```

The `Expansion#builder` method receives a String argument, this will be the name of the expansion, which will be used to name the placeholders, for example: `<example_name>`, `<example_online_players>`, etc

## Placeholders Creation

In each placeholder registration method you are provided with [ArgumentQueue](https://jd.adventure.kyori.net/text-minimessage/4.10.1/net/kyori/adventure/text/minimessage/tag/resolver/ArgumentQueue.html) and [Context](https://jd.adventure.kyori.net/text-minimessage/4.10.1/net/kyori/adventure/text/minimessage/Context.html) arguments that come from [MiniMessage](https://docs.adventure.kyori.net/minimessage/api.html#handling-arguments). This is so that you can make powerful placeholders that support arguments

In each placeholder registration method, you have to return a Tag with the required component modification, see the [MiniMessage documentation for more information](https://docs.adventure.kyori.net/minimessage/api.html#tags)

### Global Placeholder

In MiniPlaceholders you can create global placeholders, which can be called without the need for an Audience argument

```JAVA
// example placeholder name: `<example_online_players>`
builder.globalPlaceholder("online_players", (queue, ctx) -> {
    // calculate stuff

    // At the end you must return a Tag according to the information you have computed    
    // For example, this is an empty Tag that inserts an empty component
    return TagUtils.EMPTY_TAG;
});
```



### Audience Placeholder


```JAVA
// example placeholder name: `<example_player_name>`
builder.audiencePlaceholder("player_name", (audience, queue, ctx) -> {
    // calculate stuff

    // At the end you must return a Tag according to the information you have computed    
    // For example, this is an empty Tag that inserts an empty component
    return TagUtils.EMPTY_TAG;
});
```

### Relational Placeholder


```JAVA
// example placeholder name: `<example_rel_are_enemies>`
builder.relationalPlaceholder("are_enemies", (audience, otherAudience, queue, ctx) -> {
    // calculate stuff

    // At the end you must return a Tag according to the information you have computed    
    // For example, this is an empty Tag that inserts an empty component
    return TagUtils.EMPTY_TAG;
});
```

### Filters
In the builder you are provided with filters to ensure that whether or not the audiences received in the relational and audience placeholders inherit from the required type, so that you can cast the audience without the possibility of a ClassCastException
```JAVA
builder.filter(Player.class);
```

In addition, you can filter by means of a Predicate for better filtering. This filter will be performed after the class filter in case it is not null, so you can also cast without problems here
```JAVA
builder.filter(aud -> aud instanceof Player && aud instanceof Identified);
```

It will only filter with the existing filters, if the class filter is null, it will only filter by the Predicate, and if both are null, no audience filtering will be performed

### Expansion Registration

You can register the expansion for use in MiniPlaceholders main class static methods.

You need to create the expansion first. This expansion can be used [Standalone](https://github.com/4drian3d/MiniPlaceholders/wiki/Integration#single-expansion-usage)
```JAVA
// Expansion creation
Expansion expansion = builder.build();

// Here you can register the expansion
expansion.register();
```