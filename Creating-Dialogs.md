# Creating Dialogs

All dialogs are stored in the `plugins/ADialogAPI/dialogs/` folder as `.yml` files.

## Configuration Structure
Each dialog file consists of a header (settings) and a body (content).

### Global Settings
| Key | Type | Description |
| :--- | :--- | :--- |
| `title` | String | Title of the dialog window (supports MiniMessage). |
| `can_close_with_escape` | Boolean | Allow closing the dialog with the ESC key. |
| `type` | String | `notice` (one button) or `confirmation` (two buttons). |
| `cooldown` | Integer | Delay in seconds before reopening. |
| `open_command` | String | Register a custom command to open this dialog. |
| `open_permission` | String | Permission required to open command. |

### Dialog Body
The `body` section is a list of elements shown to the player:
* **text**: Simple message line.
* **item**: Visual item.

```yaml
body:
  - type: item
    material: GOLDEN_APPLE
    count: 1

  - type: text
    content: "<green>Hello, <player>!"
```
