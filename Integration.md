## Obtaining Placeholders

You can get the required plugin placeholders whenever you want, from the methods located in the main `MiniPlaceholders` class

### Global

```JAVA
TagResolver resolver = MiniPlaceholders.getGlobalPlaceholders();

Component parsedMessage = MiniMessage.miniMessage().deserialize("Online Players: <proxy_online_players>", resolver);
```

### Audience
```JAVA
Player player = event.getPlayer();

TagResolver resolver = MiniPlaceholders.getAudiencePlaceholders(player);

Component parsedMessage = MiniMessage.miniMessage().deserialize("Player name: <player_name>", resolver);
```

### Relational

```JAVA
Player mainPlayer = event.getPlayer();
Player playerTwo = event.getAttacker();

TagResolver resolver = MiniPlaceholders.getRelationalPlaceholders(mainPlayer, playerTwo);

Component parsedMessage = MiniMessage.miniMessage().deserialize("Player name: <player_name>, Attacker Name: <example_war_plugin_rel_attacker_name>", resolver);
```

## Single Expansion usage
You can also use unregistered Expansions to obtain placeholders. This can be useful for example, for an internal expansion of your plugin.


```JAVA
Expansion expansion = Expansion.builder("internal")
    .globalPlaceholder("sum", (queue, ctx) -> {
        int sum = 0;
        while (queue.hasNext()) {
          sum += queue.pop().asInt().orElse(0);
        }
        return Tag.selfClosingInserting(Component.text(sum));
    })
    .build();

Component parsed = MiniMessage.miniMessage().deserialize("Sum of several numbers: <internal_sum:1:2:3:4:10:50>", expansion.globalPlaceholders());

assert PlainTextComponentSerializer.plainText().serialize(parsed).equals("Sum of several numbers: 70");

```