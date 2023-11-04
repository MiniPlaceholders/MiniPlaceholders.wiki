() = Optional

[] = Required

# Built-in
## Server Expansion

```
- <server_name>

Shows you the name of the server

- <server_version>

Shows you the server version

- <server_online>

Shows you the number of online users

- <server_max_players>

Shows you the maximum number of users that can enter the server

- <server_unique_joins>

Shows you the number of users who have ever logged in to the server

**Be careful with this placeholder, it can be quite heavy depending on the number of registered players**

- <server_tps_1>

Shows you the ticks per second of the server 1 minute ago

- `<server_tps_5>`

Shows you the ticks per second of the server 5 minutes ago

- <server_tps_15>

Shows you the ticks per second of the server 15 minutes ago

- <server_mspt>

Shows you the delay in milliseconds elapsed per current tick

- <server_has_whitelist>

Returns true if the server has whitelist, otherwise false

- <server_total_chunks>

Returns the total number of chunks loaded

- <server_total_entities>

Returns the total number of loaded entities

- <server_datapack_list>

Returns the list of enabled datapacks

- <server_datapack_count>

Returns the number of enabled datapacks
```

## Proxy Expansion
```
- <proxy_online_players:(server)>

Returns the number of connected users.
Optionally accepts a server value to show the number of connected users on that server

- <proxy_server_count>

Returns the number of registered servers

- <proxy_is_player_online:[player]>

Returns true if the player is connected, otherwise false

- <proxy_version>

Return version of Velocity
```
# External

## [Player](https://github.com/4drian3d/Player-Expansion)

*This expansion does not require any plugin to work.*

### Velocity
```
- <player_name>

- <player_client>

- <player_ping>

- <player_locale>

- <player_current_server>

- <player_mods>

- <player_tab_header>

- <player_tab_footer>
```

### Paper
```
- <player_name>

- <player_displayname>

- <player_ping>

- <player_client>

- <player_world>

- <player_team>

- <player_tab_header>

- <player_tab_footer>
```
## [Expresions](https://github.com/Sliman4/Expressions-Expansion)

*This expansion does not require any plugin to work.*

Check all available placeholders of this expansion [here](https://github.com/Sliman4/Expressions-Expansion#expressions-expansion)

## [LuckPerms](https://luckperms.net/)

[Expansion Download Link](https://github.com/4drian3d/LuckPerms-Expansion)

**Platform independient**
```
- <luckperms_prefix>

- <luckperms_suffix>

- <luckperms_has_permission:permission>

- <luckperms_check_permission>

- <luckperms_in_group>

- <luckperms_inherited_groups>

- <luckperms_primary_group_name>

- <luckperms_inherits_group>
```
## [Spark](https://spark.lucko.me/)

[Expansion Download and Wiki Link](https://github.com/MiniPlaceholders/Spark-Expansion)

## [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)

[Expansion Download and Wiki Link](https://github.com/MiniPlaceholders/PlaceholderAPI-Expansion)


## [ChatRegulator](https://github.com/4drian3d/ChatRegulator)
**Expansion integrated**

**Only Velocity**
```
- <chatregulator_infractions_count:[infraction type]>
```
## [AuthmeVelocity](https://github.com/4drian3d/AuthmeVelocity)
**Expansion integrated**

**Platform independient**
```
- <authme_is_logged>

- <authme_is_player_logger:[player name]>
```
## [ClientCatcher](https://modrinth.com/plugin/clientcatcher)

**Expansion integrated**
```
- <clientcatcher_client>

- <clientcatcher_mods>

- <clientcatcher_player_client:[player name]>

- <clientcatcher_player_mods:[player name]>
```
## [Creative faces](https://github.com/unnamed/creative-faces)

```
- <faces_player>
```

## [unemojis](https://modrinth.com/plugin/unemojis)

```
- <unemoji_emoji:[id]>
```

## [ViaVersion](https://viaversion.com)

[Expansion Download and Wiki Link](https://modrinth.com/plugin/miniplaceholders-viaversion-expansion)

```
- <viaversion_player_protocol_version>

- <viaversion_player_protocol_id>
```

## [EpicGuard](https://modrinth.com/plugin/epicguard)

```
- <epicguard_attack_status>
- <epicguard_connections_per_second>
```

## [Bending](https://modrinth.com/plugin/bending)

```
- <bending_elements>
- <bending_element>
- <bending_display_name>
- <bending_selected_ability>
- <bending_ability_info>
```

## [Vault](https://www.spigotmc.org/resources/vault.34315/)

[Expansion Download and Wiki Link](https://modrinth.com/plugin/miniplaceholders-vault-expansion)

## [ItemDisplay](https://modrinth.com/plugin/miniplaceholders-itemdisplay-expansion) 

```
<item_display_main_hand:(name)>
Displays the item that the player has in the main hand in chat.

<item_display_off_hand:(name)>
Displays the item that the player has in the off hand in chat.
```

## [Insights](https://modrinth.com/plugin/insights)

[Expansion Download and Wiki Link](https://modrinth.com/plugin/miniplaceholders-insights-expansion)

## [tags](https://hangar.papermc.io/broccoli/tags)

```
<tags_current>

Displays the current player tag
```