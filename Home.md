# ChunkTicker Wiki

ChunkTicker keeps selected chunks permanently loaded and fully entity ticking, so farms keep running when no player is online.

## What is ChunkTicker?

ChunkTicker is a lightweight [Paper](https://papermc.io/) plugin. It registers chunk tickets at Level 31 (entity ticking) for every chunk you add, and it runs the vanilla natural spawner for those chunks so mobs also spawn without a player nearby.

- Mob farms keep producing: creepers, hoglins, iron golems and more
- Villager AI runs, so iron golem spawning works
- Redstone contraptions keep firing
- Crops, furnaces and hoppers keep processing
- No other plugin is required

## Quick Start

1. Copy `ChunkTicker_1.2_26.x.jar` (Paper 26.x) or `ChunkTicker_1.2_1.21.x.jar` (Paper 1.21.x) into your `plugins/` folder.
2. Start the server.
3. Stand in the chunk you want to keep loaded.
4. Run `/ct set`.
5. The chunk now ticks permanently.

## Wiki Pages

| Page | Description |
|---|---|
| [Installation](Installation) | Requirements, install steps, updating |
| [Commands](Commands) | Every `/ct` subcommand with examples |
| [Permissions](Permissions) | Permission nodes and LuckPerms examples |
| [Configuration](Configuration) | Every `config.yml` option explained |
| [Ticket-Modes](Ticket-Modes) | What the PLUGIN and FORCED tickets do |
| [Mob-Spawning](Mob-Spawning) | How mobs spawn without players and which limits apply |
| [FAQ](FAQ) | Common questions and troubleshooting |

## Compatibility

| | |
|---|---|
| Server software | Paper 26.1 to 26.3 or Paper 1.21 to 1.21.x (Purpur and Pufferfish should work as Paper forks) |
| Java | 25+ for Paper 26.x, 21+ for Paper 1.21.x |
| Permission plugins | LuckPerms or any Bukkit-compatible system |

Spigot and Folia are not supported.
