# Permissions

All ChunkTicker permissions default to **OP only**. Use a permissions plugin like [LuckPerms](https://luckperms.net/) to grant them to specific players or groups.

---

## Permission nodes

| Permission | Grants access to | Default |
|---|---|---|
| `chunksticker.admin` | All permissions below (parent node) | `op` |
| `chunksticker.set` | `/ct set` | `op` |
| `chunksticker.delete` | `/ct delete` | `op` |
| `chunksticker.list` | `/ct list` | `op` |
| `chunksticker.toggle` | `/ct on` and `/ct off` | `op` |
| `chunksticker.reload` | `/ct reload` | `op` |
| `chunksticker.status` | `/ct status` | `op` |

`chunksticker.admin` is a **parent permission** - granting it automatically grants all children.

---

## LuckPerms examples

### Grant all permissions to the `admin` group
```
/lp group admin permission set chunksticker.admin true
```

### Grant only set/delete/list/status to a `builder` group
```
/lp group builder permission set chunksticker.set true
/lp group builder permission set chunksticker.delete true
/lp group builder permission set chunksticker.list true
/lp group builder permission set chunksticker.status true
```

### Grant a single permission to one player
```
/lp user Steve permission set chunksticker.set true
```

### Revoke a permission
```
/lp group builder permission unset chunksticker.set
```

---

## plugin.yml inheritance

ChunkTicker declares the permission tree in `plugin.yml`:

```yaml
permissions:
  chunksticker.admin:
    children:
      chunksticker.set: true
      chunksticker.delete: true
      chunksticker.list: true
      chunksticker.toggle: true
      chunksticker.reload: true
      chunksticker.status: true
```

Any Bukkit-compatible permissions plugin (GroupManager, PermissionsEx, etc.) will read this hierarchy automatically.
