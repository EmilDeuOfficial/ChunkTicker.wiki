# Configuration

The config file is `plugins/ChunkTicker/config.yml`. It is created with default values on the first start.

Apply changes without a restart with `/ct reload`. The `force-spawning` section is read once at startup and needs a restart.

## Full default config

```yaml
# ChunkTicker configuration
# Apply changes without a restart with /ct reload.

# Master switch. Also changed by /ct on and /ct off.
# false = no tickets are set, the chunk list is kept.
global-enabled: true

# Ticket mode: plugin | forced | both (recommended)
#   plugin  -> addPluginChunkTicket()  (TicketType.PLUGIN, Level 31)
#   forced  -> setChunkForceLoaded()   (TicketType.FORCED, Level 31)
#   both    -> both tickets applied, most reliable for mob farms
ticket-mode: both

# Language of plugin messages: en, de, ru, es, fr, ja, zh
language: en

# Natural mob spawning in registered chunks while no player is nearby.
# Each cycle runs the vanilla NaturalSpawner for every registered chunk.
# If that fails or spawns nothing in a cycle, a Bukkit based spawner runs and uses the limits below.
force-spawning:
  enabled: true

  # How often a spawn attempt runs, in ticks. 400 = 20 seconds.
  interval-ticks: 400

  # Probability from 0.0 to 1.0 that a chunk gets a spawn attempt in a cycle.
  # 0.3 = roughly 1 in 3 cycles per chunk.
  spawn-chance: 0.3

  # Cap on the total number of hostile and passive mobs across all registered
  # chunks combined. Once reached, no more of that category spawn.
  global-hostile-cap: 15
  global-passive-cap: 12

  # Per-chunk cap. A chunk with at least this many mobs of a category is skipped.
  max-hostile-per-chunk: 3
  max-passive-per-chunk: 2

# Managed automatically, only edit while the server is stopped.
chunks: []
```

## Option reference

### `global-enabled`

| | |
|---|---|
| Type | `boolean` |
| Default | `true` |
| Command | `/ct on` / `/ct off` |

Controls whether ChunkTicker is active at all. When `false`, all tickets are removed and no mobs are spawned. The `chunks` list is not affected, so switching back to `true` restores every ticket. The value is updated by `/ct on` and `/ct off`.

### `ticket-mode`

| | |
|---|---|
| Type | `string` |
| Default | `both` |
| Options | `plugin`, `forced`, `both` |

Selects which chunk ticket types are applied. See [Ticket-Modes](Ticket-Modes). Any other value is treated as `both`.

### `language`

| | |
|---|---|
| Type | `string` |
| Default | `en` |
| Options | `en`, `de`, `ru`, `es`, `fr`, `ja`, `zh` |

Language of command messages. The file is copied to `plugins/ChunkTicker/lang/messages_<code>.yml` and can be edited. An unknown code falls back to `en`, and missing keys fall back to the English texts in the JAR.

### `force-spawning.enabled`

| | |
|---|---|
| Type | `boolean` |
| Default | `true` |

Turns the spawn task off completely when `false`. Chunks stay loaded and ticking, but no mobs are spawned by the plugin.

### `force-spawning.interval-ticks`

| | |
|---|---|
| Type | `integer` |
| Default | `400` |

Ticks between two spawn cycles. 20 ticks are one second, so 400 is 20 seconds.

### `force-spawning.spawn-chance`

| | |
|---|---|
| Type | `double` |
| Default | `0.3` |

Chance per chunk and cycle for a spawn attempt, from `0.0` to `1.0`. Used by the Bukkit fallback spawner only.

### `force-spawning.global-hostile-cap` and `global-passive-cap`

| | |
|---|---|
| Type | `integer` |
| Default | `15` and `12` |

Maximum number of hostile and passive mobs across all registered chunks combined. Used by the Bukkit fallback spawner only. The vanilla spawner applies Paper's own mob caps.

### `force-spawning.max-hostile-per-chunk` and `max-passive-per-chunk`

| | |
|---|---|
| Type | `integer` |
| Default | `3` and `2` |

A chunk that holds at least this many mobs of a category gets no new mob of that category. Used by the Bukkit fallback spawner only.

### `chunks`

| | |
|---|---|
| Type | `list` |
| Default | `[]` |

The registered chunks. Each entry has a world name and chunk coordinates, not block coordinates:

```yaml
chunks:
  - world: world
    x: 0
    z: 0
  - world: world_nether
    x: -5
    z: 12
```

Edit this list only while the server is stopped, or run `/ct reload` afterwards. Entries without a world are skipped on load.

## Adding chunks by hand

1. Stop the server.
2. Open `plugins/ChunkTicker/config.yml`.
3. Add entries under `chunks:`.
4. Start the server.

Chunk X is the block X divided by 16, rounded down. Chunk Z works the same way.
