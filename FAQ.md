# FAQ

### Which Minecraft versions are supported?

Paper 26.1 to 26.3 with Java 25 (`ChunkTicker_x.x_26.x.jar`) and Paper 1.21 to 1.21.x with Java 21 (`ChunkTicker_x.x_1.21.x.jar`). Paper changed its version scheme with 26.1. The 26.x JAR declares `api-version: '26.1'` and was compiled against 26.1.2, the 1.21 JAR declares `api-version: '1.21'` and was compiled against 1.21.8. Both JARs have the same features, only the build target differs. Servers older than 1.21 are not supported.

### Mobs are not spawning in my registered chunks.

1. Run `/ct status`. It has to say `ACTIVE`.
2. Run `/ct list` and check that the chunk is registered, in the right world.
3. Check that `force-spawning.enabled` is `true`. The first spawns come after one `interval-ticks` cycle, 20 seconds by default.
4. Check the `doMobSpawning` gamerule. Hostile mobs need darkness, and some mobs only spawn in certain biomes, for example hoglins in the Crimson Forest.
5. Look at the console for a line starting with `NmsSpawner failed`. After that line the Bukkit fallback with its own caps is active, see [Mob-Spawning](Mob-Spawning).

### Iron golems are not spawning in my farm.

Iron golem spawning depends on villager AI, not on the mob spawner. The villagers have to be in an entity ticking chunk, which ChunkTicker provides, and they need to work and sleep for a few in-game days after the chunk is registered.

### How many chunks can I register?

The plugin has no hard limit, but every entity ticking chunk runs entity AI, spawn checks and Redstone every tick. As a rough guide, 1 to 10 chunks have a negligible effect, 10 to 50 chunks have a small effect that is worth watching in the TPS, and more than 50 chunks need strong hardware.

### What happens to the chunks when the server stops?

All tickets are removed on shutdown. The chunk list stays in `config.yml` and the tickets are applied again on the next start, if `global-enabled` is `true`.

### What happens when I run `/ct off`?

All tickets are removed at once, the chunks can unload and no mobs are spawned. The chunk list is kept. `/ct on` restores everything.

### Can I register chunks in the Nether or the End?

Yes. Stand in that dimension and run `/ct set`. The world name is saved with the chunk.

### Does it work with Purpur or Pufferfish?

They are Paper forks and should work, but only Paper is tested.

### Does it work with Folia?

No. Folia has a different threading and chunk loading model that is incompatible with the Paper chunk ticket API.

### The TPS dropped after registering chunks.

Every registered chunk adds load. Reduce the number of chunks or the radius, raise `force-spawning.interval-ticks`, or run `/ct off` to pause everything for a test.

### Can I edit `config.yml` while the server is running?

Yes, then run `/ct reload`. Edit the `chunks` list only while the server is stopped. Changes to the `force-spawning` section need a restart.
