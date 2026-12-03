<img src="cic/images/Creative%20Inventory%20Control%20Icon.png" alt="CreativeItemControl" width="96" height="96" align="right">

# CreativeItemControl

This is a ~~updated version~~ re-implementation of
[CreativeItemControl](https://www.spigotmc.org/resources/creativeitemcontrol.9471/),
which supports Minecraft **1.7.10 – 26.x**.

> **NOTE:** As of version 6.0.0, the list of Creative inventory items is
> generated from the server's own Creative inventory the first time the plugin
> runs on a new server version (Paper 1.20.5+ and Minecraft 26.1+). On other
> servers, the list bundled with the plugin is used. We no longer need to worry
> about missing new blocks or items! See [Items File](#items-file).

## New Permissions

### `creativeitemcontrol.menu.saved`

Players with this permission are allowed to restore items from their
**Saved Toolbar**, even if those items are not available in the Creative
inventory.

Players without this permission can still restore saved items if they
have permission to access the Creative menu from which the item originated.

## About CreativeItemControl

Originally based on CreativeItemControl, this anti-cheat plugin prevents
players from spawning custom items using hacked clients and allows server
administrators to restrict which items can be accessed through Creative menus.

## Features

- Blocks access to items not available in Creative menus.
- Selectively blocks access to specific Creative menus.
- Prevents hacked clients from spawning OP-me books.
- Prevents hacked clients from spawning command blocks.
- Prevents hacked clients from spawning items with custom NBT.
- Does not block crafted or enchanted items unavailable in Creative menus
  unless explicitly blacklisted.
- Selectively blocks access to specific items.
- Customisable permission messages.
- Customisable broadcast messages and recipients.
- Custom commands on violations, including automatic kicks or bans.
- Ability to broadcast full item NBT to identify exactly what was blocked.
- Whitelist support to allow custom NBT on selected items.

## Commands

`/cic` is an alias of `/creativeitemcontrol`.

| Command | Permission | Description |
| --- | --- | --- |
| `/cic help` | — | Lists the commands. |
| `/cic reload` | `creativeitemcontrol.reload` | Reloads the configuration and the items file. |
| `/cic debug on [keys...]` | `creativeitemcontrol.debug` | Turns on debug logging, for all keys or the given ones. |
| `/cic debug off` | `creativeitemcontrol.debug` | Turns off debug logging. |
| `/cic debug keylist` | `creativeitemcontrol.debug` | Lists the debug keys. |

## Permissions

### General Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `creativeitemcontrol.*` | `op` | Grants access to all CreativeItemControl permissions. |
| `creativeitemcontrol.reload` | `op` | Allows use of the `/cic reload` command. |
| `creativeitemcontrol.debug` | `op` | Allows use of the `/cic debug` command. |
| `creativeitemcontrol.updates` | `op` | Tells the player when a new version is released. |
| `creativeitemcontrol.bypass` | `op` | Bypasses all CreativeItemControl checks. |
| `creativeitemcontrol.menu.*` | `op` | Grants access to items from all Creative menu tabs. |
| `creativeitemcontrol.menu.saved` | `op` | Allows restoration of items from the Saved Toolbar. |
| `creativeitemcontrol.drop` | `op` | Allows players to drop items from their inventory, excluding the Creative mode inventory. |

### Creative Menu Permissions

All permissions listed in this section default to `true`.

| Permission | Minecraft Version | Creative Menu |
| --- | --- | --- |
| `creativeitemcontrol.menu.building_blocks` | >= 1.19 | Building Blocks |
| `creativeitemcontrol.menu.building` | < 1.19 | Building Blocks |
| `creativeitemcontrol.menu.colored_blocks` | >= 1.19.3 | Colored Blocks |
| `creativeitemcontrol.menu.natural_blocks` | >= 1.19.3 | Natural Blocks |
| `creativeitemcontrol.menu.functional_blocks` | >= 1.19.3 | Functional Blocks |
| `creativeitemcontrol.menu.decorations` | <= 1.19.2 | Decorations |
| `creativeitemcontrol.menu.decoration` | < 1.9 | Decorations |
| `creativeitemcontrol.menu.redstone_blocks` | >= 1.19.3 | Redstone Blocks |
| `creativeitemcontrol.menu.redstones` | < 1.19.2 | Redstone |
| `creativeitemcontrol.menu.redstone` | < 1.9 | Redstone |
| `creativeitemcontrol.menu.tools_&_utilities` | >= 1.19.3 | Tools & Utilities |
| `creativeitemcontrol.menu.transportation` | — | Transportation |
| `creativeitemcontrol.menu.misc` | <= 1.19.2 | Miscellaneous |
| `creativeitemcontrol.menu.miscellaneous` | < 1.9 | Miscellaneous |
| `creativeitemcontrol.menu.food_&_drinks` | >= 1.19.3 | Food & Drinks |
| `creativeitemcontrol.menu.food` | >= 1.9 | Food |
| `creativeitemcontrol.menu.foodstuffs` | < 1.9 | Foodstuffs |
| `creativeitemcontrol.menu.tools` | <= 1.19.2 | Tools |
| `creativeitemcontrol.menu.combat` | — | Combat |
| `creativeitemcontrol.menu.ingredients` | >= 1.19.3 | Ingredients |
| `creativeitemcontrol.menu.spawn_eggs` | >= 1.19.3 | Spawn Eggs |
| `creativeitemcontrol.menu.brewing` | <= 1.19.2 | Brewing |
| `creativeitemcontrol.menu.materials` | < 1.12 | Materials |

### Blacklist Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `creativeitemcontrol.blacklist.*` | `op` | Grants access to items listed in all blacklists. |
| `creativeitemcontrol.blacklist.<name>` | `op` | Grants access to items in the specified blacklist. |

Blacklist names are defined in the configuration file. For example:

- `creativeitemcontrol.blacklist.basic`
- `creativeitemcontrol.blacklist.spawner`
- `creativeitemcontrol.blacklist.limited`

## Configuration

The plugin supports custom blacklists, NBT whitelists, violation messages,
administrative broadcasts, commands, rate-limit responses, and event
priorities.

### Items File

The items of each Creative menu tab are read from `items_<version>.yml` in the
plugin folder, e.g. `items_26.3.0.yml`. When that file is not there yet:

1. With `generateItems: true` (the default), it is generated from the server's
   own Creative inventory. This works on Paper 1.20.5+ and Minecraft 26.1+.
2. Otherwise, or if generation is not possible, the file bundled with the plugin
   is used.

An existing file is never overwritten. Delete it and restart (or run
`/cic reload`) to regenerate it, e.g. after updating the server.

### Message Placeholders

The following placeholders can be used in messages and commands:

| Placeholder | Description |
| --- | --- |
| `%1$s` | Player name |
| `%2$s` | Item name |
| `%3$s` | Full item NBT |
| `%3$.80s` | Full item NBT, limited to 80 characters |

### Sample Configuration

<details>
<summary>Click to expand the sample config.yml</summary>

```yaml
# Rate limiting (defaults to disabled).
# Limits item clicks or drops to rateLimit per rateLimitTime seconds.
#
# rateLimit: 10
# rateLimitTime: 60

# Generate the items file from the server's own Creative inventory
# when it is not in the plugin folder (see Items File above).
generateItems: true

# Custom blacklists
#
# You can name these whatever you want. A permission with the
# appropriate name will be created automatically.
#
# The lists below serve only as examples. Feel free to rename,
# remove or add lists according to your server's needs.

blacklist:
  basic:
    items:
      - 'minecraft:barrier'
      - 'minecraft:water_bucket'
      - 'minecraft:flint_and_steel'
      - 'minecraft:monster_egg'

  spawner:
    items:
      - 'minecraft:mob_spawner'
      # - 'minecraft:spawn_egg'

  limited:
    items:
      - 'minecraft:lava_bucket'
      - 'minecraft:tnt'
      - 'minecraft:tnt_minecart'

# Whitelist - items to allow arbitrary NBT on.
# Enchanted items may not be safe, e.g. looting 32000.

whitelist:
  item0:
    type: 'minecraft:diamond_sword'
    tags:
      - "{HideFlags : 1}"

  item1:
    type: 'minecraft:skull'

# Message placeholders:
# %1$s - Player name.
# %2$s - Item name.
# %3$s - Full item NBT.
#
# You can limit the length of strings:
# %3$.80s - Full item NBT (limited to 80 characters).

# Action when a player spawns an item not in the Creative menu.

unavailable:
  # Optional, defaults to true
  # block: true

  # Optional, if not set, no message is sent.
  message: 'You do not have permission for %2$s.'

  # Optional, defaults to bukkit.broadcast.admin
  # broadcastPermission: bukkit.broadcast.admin

  # Optional, if not set, no broadcast is sent.
  broadcastMessage: '%1$s attempted to spawn in %3$s'

  # List of commands to run.
  # commands:
  #   - 'kick %1$s You do not have permission for %2$s.'

# Action when a player spawns an item in the Creative menu
# they do not have permission for.
# Any of the values from the unavailable action can be set here.

nopermission:
  # Optional, defaults to true
  # block: true
  message: 'You do not have permission for %2$s.'

# Action when a player spawns an item which is blacklisted.
# Any of the values from the unavailable action can be set here.

blacklisted:
  # Optional, defaults to true
  # block: true
  message: 'You do not have permission for %2$s.'

# Action when a player spawns an item which is whitelisted.
# Any of the values from the unavailable action can be set here.

whitelisted:
  # Optional, defaults to true
  # block: true
  message: 'You do not have permission for %2$s.'

# Action when a player exceeds the item click/drop rate limit.
# Note: This check is performed first.
# This might be extremely spammy for admins.

onRateLimit:
  broadcastMessage: '%1$s exceeded rate limit for inventory clicks or dropped items'
  message: 'Do not click so fast!'

# Blacklist checks in Survival mode.

checkInSurvival:
  # Setting this option to true will check blacklists in Survival mode.
  block: false

  # Optional, if not set, no message is sent.
  message: 'You do not have permission for %2$s.'

  # Optional, defaults to bukkit.broadcast.admin
  # broadcastPermission: bukkit.broadcast.admin

  # Optional, if not set, no broadcast is sent.
  broadcastMessage: '%1$s attempted to spawn in %3$s'

  # List of commands to run.
  # commands:
  #   - 'kick %1$s You do not have permission for %2$s.'

# Action when a player drops an item in the Creative menu
# they do not have permission for.
# Any of the values from the unavailable action can be set here.

nodroppermission:
  message: 'You do not have permission to drop %2$s.'

# Adjust these event priorities if event processing by this
# plugin interferes with other plugins.

eventprioritymap:
  InventoryCreativeEvent: "LOWEST"
  PlayerDropItemEvent: "LOWEST"
  PlayerPickupItemEvent: "LOWEST"
  EntityPickupItemEvent: "LOWEST"

# Set these to false to skip checking picked-up or dropped items.

checks:
  ItemPickup: true
  ItemDrop: true
```

</details>