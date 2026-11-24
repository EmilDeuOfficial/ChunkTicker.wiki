# Ticket Modes

This page explains the three values of `ticket-mode` in `config.yml`.

## Chunk loading levels

Minecraft uses a level system to decide how loaded a chunk is:

| Level | State | What runs |
|---|---|---|
| 31 and lower | Entity ticking | Entities, mobs, Redstone, villager AI, crop growth |
| 32 | Block ticking | Block updates only, no entities |
| 33 | Border | Accessible, nothing ticks |
| 34 and higher | Inaccessible | Not usable |

ChunkTicker always targets Level 31. This is the level Minecraft uses for chunks inside a player's view distance.

## Available modes

### `plugin`

Uses `World.addPluginChunkTicket()`, which registers a `PLUGIN` ticket at Level 31.

- Stays until it is removed
- Tracked per plugin, so it is removed when the plugin is disabled
- Eligible for mob spawning

### `forced`

Uses `World.setChunkForceLoaded(true)`, which registers a `FORCED` ticket at Level 31.

- Stays until it is removed
- Vanilla also stores forced chunks in the world data, ChunkTicker removes them on disable
- Same loading level as `plugin`

### `both`

Applies the `PLUGIN` and the `FORCED` ticket to every registered chunk. This is the recommended value, because the chunk stays loaded even if one of the two systems hits an edge case.

## Why not `TicketType.UNKNOWN`?

`UNKNOWN` is a vanilla ticket with a timeout of 1 tick. It expires after a single server tick and is meant for short internal operations such as a portal search. Using it for permanent loading would mean re-applying it every tick. ChunkTicker uses `PLUGIN` and `FORCED`, which do not expire.

## Changing the mode

```yaml
ticket-mode: both
```

Run `/ct reload` to apply the change without a restart.
