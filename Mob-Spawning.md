# Mob Spawning

A loaded chunk does not spawn mobs on its own when no player is online, because the vanilla spawn cycle starts from the position of players. ChunkTicker adds a spawn task for the registered chunks.

## The vanilla spawner

Every `force-spawning.interval-ticks` the task calls `NaturalSpawner.spawnForChunk` through NMS for each registered chunk, for every spawn category except MISC. This is the same code Minecraft runs for chunks around a player, so biome spawn lists, light levels, spawn conditions and structure rules apply. Paper can skip chunks that have no player nearby when `per-player-mob-spawns` is `true` in its world config. If a cycle adds no mob, ChunkTicker runs the Bukkit spawner for that cycle.

## The Bukkit fallback

If the NMS call throws an exception, ChunkTicker logs a warning and switches to a Bukkit based spawner until the server restarts. A server update that changes the internal spawner API is the usual reason. The fallback follows these rules:

1. The task counts all hostile and passive mobs across all registered chunks. Animals that wander into the next registered chunk still count.
2. Each chunk rolls `spawn-chance` per cycle.
3. A chunk with at least `max-hostile-per-chunk` hostile or `max-passive-per-chunk` passive mobs is skipped for that category.
4. The global caps `global-hostile-cap` and `global-passive-cap` stop all further spawns of that category.
5. The biome is read at the real spawn height, not at sea level. Ancient Cities in Deep Dark below a different surface biome are excluded.
6. Hostile mobs do not spawn in Mushroom Fields. Nothing spawns in Deep Dark.

Hostile spawns in the Overworld need a dark spot with no block light. Passive mobs spawn in the Overworld only. Mob lists are biome based, for example Hoglin and Piglin in the Crimson Forest, Magma Cube in Basalt Deltas, Enderman in the End.

## Iron golems

Iron golems are not spawned by the task. They come from the villager AI, which runs because the chunk is entity ticking. Villagers need to work and sleep for a few in-game days before a farm produces golems.

## Turning it off

Set `force-spawning.enabled: false` and restart the server. Chunks stay loaded and ticking, only the spawn task is removed.
