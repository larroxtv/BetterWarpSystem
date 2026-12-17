![Slogan](https://cdn.modrinth.com/data/cached_images/8c6523b4f7db0a49d11f606fc5222efcdc9da1a8.png)

# BetterWarpSystem

> [!NOTE]
> BetterWarpSystem is discontinued. Use [WarpSystem](https://github.com/erikzimmermann/WarpSystem-Code) instead.

A warp plugin for Bukkit, Spigot and Paper. Players set, list and teleport to named warps. Messages, colors and sounds are configurable, and deleting a warp needs a confirmation.

Warps are saved as YAML files on disk. Notifications go to chat, the actionbar or both.

## Install

1. Download the `.jar` file.
2. Put it in your server's `plugins` folder.
3. Restart the server. The config is generated on first start.
4. Edit `plugins/WarpSysPlugin/config.yml`, then run `/warpsysreloadconfig` to apply changes.

## Commands

| Command | Description | Permission |
|:--------|:------------|:----------:|
| `/setwarp <name>` | Set a warp at your location | `warpsystem.setwarp` |
| `/warp <name>` | Teleport to a warp | everyone |
| `/warps` | List all warps | everyone |
| `/delwarp <name>` | Start deleting a warp | `warpsystem.delete` |
| `/delwarp confirm <name>` | Confirm the deletion within the time limit | `warpsystem.delete` |
| `/warpsysreloadconfig` | Reload the config | `warpsystem.*` |

All three permissions default to OP. `warpsystem.*` grants everything.

## Configuration

| Setting | Default | Description |
|:--------|:-------:|:------------|
| `actionbar` | `true` | Show actionbar notifications |
| `message` | `true` | Send chat messages |
| `sound` | `true` | Play sounds on actions |
| `color.primary` | `&7` | Primary text color |
| `color.secondary` | `&a` | Highlight color |
| `warps.folder` | `warplocations` | Folder for warp files |

Sounds use Bukkit `Sound` enum names. An invalid name falls back to the default.

```yaml
sounds:
  success: 'ENTITY_VILLAGER_TRADE'
  fail: 'ENTITY_VILLAGER_NO'
  delete_confirm: 'BLOCK_ANVIL_PLACE'

confirmation:
  delete:
    enabled: true
    ttl_seconds: 20

messages:
  warp-set: '&aSuccessfully set warp "{warp}".'
  warp-deleted: '&aWarp "{warp}" deleted successfully.'
  delete-confirm: '&ePlease confirm: &c/delwarp confirm {warp} &ewithin {seconds}s.'
```

## Requirements

Java 21 or newer, and Spigot or Paper 1.21.x.

## Troubleshooting

- Warps are not saved: the plugin needs write access to the `plugins` folder.
- A sound does not play: check the name against the Bukkit `Sound` enum.

## Issues

Bug reports and feature requests: [GitHub issues](https://github.com/larroxtv/BetterWarpSystem/issues).
