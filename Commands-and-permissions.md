# Commands & Permissions

## Commands

The main command is `/adialogapi` with the aliases `/dialogapi` and `/adapi`.

| Command                              | Description                                                                     |
|:-------------------------------------|:--------------------------------------------------------------------------------|
| `/adialogapi help`                   | Show the command list in chat.                                                  |
| `/adialogapi list`                   | List all loaded dialogs with their type and registered command.                 |
| `/adialogapi info <dialog>`          | Show detailed info about a dialog (type, path, command, permission, body size). |
| `/adialogapi create <dialog>`        | Create a new blank dialog file.                                                 |
| `/adialogapi delete <dialog>`        | Delete a dialog file.                                                           |
| `/adialogapi show <dialog> [player]` | Open a dialog for yourself or another player.                                   |
| `/adialogapi reload [dialog]`        | Reload all dialogs and language files, or a single dialog by name.              |

> `<dialog>` is the relative path inside `dialogs/` **without** the `.yml` extension, e.g. `examples/notice` or `quests/quest1`.

---

## Permissions

| Permission                  | Default  | Description                                 |
|:----------------------------|:---------|:--------------------------------------------|
| `adialogapi.*`              | OP       | Full access - grants all permissions below. |
| `adialogapi.command.help`   | Everyone | View the help message.                      |
| `adialogapi.command.reload` | OP       | Reload dialogs and language.                |
| `adialogapi.command.create` | OP       | Create new dialogs.                         |
| `adialogapi.command.delete` | OP       | Delete dialogs.                             |
| `adialogapi.command.show`   | OP       | Show dialogs to players.                    |
| `adialogapi.command.list`   | OP       | List all loaded dialogs.                    |
| `adialogapi.command.info`   | OP       | View detailed dialog info.                  |

### Custom `open_command` Permissions

When a dialog has `open_permission` set, only players with that permission can use the registered command.  
The permission string is fully custom - you define it yourself:

```yaml
open_command: "daily"
open_permission: "adialogapi.dialog.daily"   # Any permission node you choose
```

Leave `open_permission: ""` to allow all players to use the command.