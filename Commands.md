# Commands

Main command: `/chunksticker`
Alias: `/ct`

`/ct list`, `/ct status`, `/ct reload`, `/ct on` and `/ct off` work from the console. `/ct set` and `/ct delete` need a player, because they use the chunk you are standing in.

## Overview

| Command | Permission | Description |
|---|---|---|
| `/ct set [radius]` | `chunksticker.set` | Register chunks |
| `/ct delete [radius]` | `chunksticker.delete` | Remove chunks |
| `/ct list` | `chunksticker.list` | List all registered chunks |
| `/ct on` | `chunksticker.toggle` | Enable ChunkTicker globally |
| `/ct off` | `chunksticker.toggle` | Disable ChunkTicker globally |
| `/ct reload` | `chunksticker.reload` | Reload config and language file |
| `/ct status` | `chunksticker.status` | Show the current state |

## `/ct set [radius]`

Registers the chunk you are standing in. With a radius, all chunks in a square of (radius * 2 + 1) x (radius * 2 + 1) around you are registered.

```
/ct set       registers the chunk you are in
/ct set 0     same as above
/ct set 1     registers a 3x3 area (9 chunks)
/ct set 2     registers a 5x5 area (25 chunks)
/ct set 5     registers an 11x11 area (121 chunks)
```

Chunks that are already registered are skipped. The chunk list is saved to `config.yml` immediately. The maximum radius is 20 (41x41 = 1681 chunks). Every loaded chunk costs server performance, so use large values with care.

## `/ct delete [radius]`

Removes the chunk tickets of the chunks around you. Chunks that are not registered are skipped, and the list is saved immediately.

```
/ct delete     removes the chunk you are in
/ct delete 1   removes a 3x3 area
/ct delete 5   removes an 11x11 area
```

## `/ct list`

Prints all registered chunks:

```
[ChunkTicker] Registered chunks (3):
  World: world  X: 0  Z: 0
  World: world  X: 1  Z: 0
  World: world_nether  X: -5  Z: 12
```

The coordinates are chunk coordinates, not block coordinates. Chunk X is the block X divided by 16, rounded down.

## `/ct on`

Enables ChunkTicker globally and applies tickets to all registered chunks at once. The setting is saved in `config.yml` (`global-enabled: true`) and survives restarts.

## `/ct off`

Disables ChunkTicker globally and removes all active tickets, so the chunks can unload. Mob spawning stops as well. The chunk list is not deleted, `/ct on` restores everything. The setting is saved in `config.yml` (`global-enabled: false`).

## `/ct reload`

Removes all tickets, re-reads `config.yml` and the language file, then applies tickets again for every listed chunk. Changes to the `force-spawning` section need a server restart.

## `/ct status`

Shows the current state:

```
[ChunkTicker] Status: ACTIVE
[ChunkTicker] Registered chunks: 5
  world: 3 chunk(s)
  world_nether: 2 chunk(s)
```
