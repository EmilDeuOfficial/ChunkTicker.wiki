# Ticket Modes

This page explains the three available values for `ticket-mode` in `config.yml` and what they mean technically.

---

## Background: Chunk loading levels

Minecraft uses a **level system** to determine how loaded a chunk is:

| Level | State | What runs |
|---|---|---|
| ≤ 31 | **Entity ticking** | Entities, mobs, Redstone, villager AI, crop growth |
| 32 | Block ticking | Block updates only, no entities |
| 33 | Border | Accessible but nothing ticks |
| ≥ 34 | Inaccessible / unloaded | Not usable |

ChunkTicker always targets **Level 31** (entity ticking). This is the same level used for chunks within a player's view distance.

---

## Available modes

### `plugin` (TicketType.PLUGIN)

Uses Paper's `World.addPluginChunkTicket()` API. This registers a `PLUGIN`-type ticket at level 31.

- Permanent until explicitly removed
- Tracked per plugin - cleanly removed when the plugin is disabled
- Fully eligible for mob spawning in Paper 1.21.x

### `forced` (TicketType.FORCED)

Uses Minecraft's `World.setChunkForceLoaded(true)` API. This registers a `FORCED`-type ticket at level 31.

- Permanent until explicitly removed
- Also persisted in the world's `level.dat` by vanilla Minecraft (ChunkTicker manages removal on disable)
- Identical loading level to `plugin`

### `both` *(recommended)*

Applies both `PLUGIN` and `FORCED` tickets to every registered chunk.

- Most aggressive - the chunk is registered in both systems
- Ensures the chunk stays loaded even if one system has an edge case
- Safest choice for mob-farm servers

---

## Why not `TicketType.UNKNOWN`?

`TicketType.UNKNOWN` is a vanilla Minecraft ticket type with `timeout = 1 tick`. It expires after a single server tick and is intended for short-lived internal operations (e.g. temporarily loading a chunk during a portal search). Using it for persistent loading would require re-applying it every tick, which is expensive and fragile.

ChunkTicker uses `PLUGIN` and `FORCED` - both permanent - instead.

---

## Changing the mode

Edit `config.yml`:

```yaml
ticket-mode: both   # or: plugin, forced
```

Then run `/ct reload` to apply the change immediately without restarting.
