# Installation

## Requirements

| Requirement | Version |
|---|---|
| Server software | Paper 26.1 to 26.3, or Paper 1.21 to 1.21.x |
| Java | 25 or higher for Paper 26.x, 21 or higher for Paper 1.21.x |

Paper 26.1 and newer need Java 25. There are two JARs, use the one that matches the server: `ChunkTicker_x.x_26.x.jar` for Paper 26.x and `ChunkTicker_x.x_1.21.x.jar` for Paper 1.21.x. Purpur and Pufferfish should work as Paper forks. Spigot and Folia are not supported.

## Step-by-step

### 1. Download the JAR

Download the latest `ChunkTicker_x.x_26.x.jar` or `ChunkTicker_x.x_1.21.x.jar` from the [Releases page](https://github.com/EmilDeuOfficial/ChunkTicker/releases).

### 2. Place it in the plugins folder

```
server/
  plugins/
    ChunkTicker_1.2_26.x.jar
```

### 3. Start the server

On the first start the plugin creates its files:

```
plugins/
  ChunkTicker/
    config.yml
    lang/
      messages_en.yml
```

The language file for the language set in `config.yml` is copied into `lang/`. Edit it to change the messages.

### 4. Verify

The console prints these lines:

```
[ChunkTicker] Language loaded: en (27 keys)
[ChunkTicker] ChunkTicker aktiviert.
```

## First use

Stand in the chunk you want to keep loaded and run:

```
/ct set
```

To keep a 3x3 area around you loaded, add a radius:

```
/ct set 1
```

The radius is measured in chunks. Radius 1 is 3x3 = 9 chunks, radius 2 is 5x5 = 25 chunks.

## Updating

1. Stop the server.
2. Replace the old JAR with the new one.
3. Start the server.

`config.yml`, including the registered chunk list, and the language files are kept. Missing message keys fall back to the English texts bundled in the JAR. New options appear in the bundled `config.yml` only, so copy them over by hand when you want to change them.

## Uninstalling

1. Run `/ct off`. All chunk tickets are removed.
2. Stop the server.
3. Delete the JAR and the `plugins/ChunkTicker/` folder.
