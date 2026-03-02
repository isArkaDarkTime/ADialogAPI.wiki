# Creating Dialogs

All dialogs are stored in `plugins/ADialogAPI/dialogs/` as `.yml` files.  
You can organise them in sub-folders (e.g. `dialogs/quests/quest1.yml`).

---

## Full File Structure

```yaml
# - Header (global settings)
title: "My Dialog"
type: notice # notice | confirmation
can_close_with_escape: true
cooldown: 0
open_command: "my-dialog"
open_permission: ""

# - Body (what the player sees)
body:
  - type: text
    content: "Hello, <player>!"
  - type: item
    material: GOLDEN_APPLE
    count: 1

# - Inputs (optional, collected before the button is clicked)
inputs:
  - type: text
    key: "nickname"
    label: "Enter your nickname"
    width: 200
    initial_value: ""
    max_length: 24

# - Actions (what happens when a button is clicked)
actions:
  ok:
    label: "✔ Confirm"
    tooltip: "Click to confirm"
    after_actions:
      - type: message
        content: "Done, <input:nickname>!"
```

---

## Global Settings

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `title` | String | - | Title of the dialog window. Supports [MiniMessage](https://docs.advntr.dev/minimessage/format.html). |
| `type` | String | - | `notice` - one OK button. `confirmation` - Yes / No buttons. |
| `can_close_with_escape` | Boolean | `true` | Whether the player can press **ESC** to close the dialog. |
| `cooldown` | Integer | `0` | Seconds before the same player can reopen this dialog. `0` = no cooldown. |
| `open_command` | String | `""` | Registers a server command that opens this dialog. Leave empty to skip. |
| `open_permission` | String | `""` | Permission node required to use `open_command`. Leave empty to allow everyone. |

---

## Body Elements

The `body` section is an ordered list of visual elements shown inside the dialog.

### `text`

A line of rich text. Supports MiniMessage and the `<player>` placeholder.  
Use an empty `content: ""` as a blank spacer line.

```yaml
- type: text
  content: "Hello, <player>!"
```

### `item`

Displays an item icon. Consecutive item entries are rendered side-by-side in a row.  
**This does not give the item** - use the [`give_item`](Actions#give_item) action for that.

```yaml
- type: item
  material: DIAMOND   # Any Bukkit Material name (case-insensitive)
  count: 1            # Visual stack size shown on the icon
```

---

## Dialog Types

### `notice`

A simple informational window with a single **OK** button.

```yaml
type: notice
actions:
  ok:
    label: "✔ Got it"
    after_actions:
      - type: message
        content: "Thanks for reading!"
```

### `confirmation`

A decision window with **Yes** and **No** buttons. Ideal for irreversible actions.

```yaml
type: confirmation
actions:
  "yes":
    label: "✔ Confirm"
    tooltip: "Proceed"
    after_actions:
      - type: console_command
        command: "reset-progress <player>"
  "no":
    label: "✘ Cancel"
    tooltip: "Go back"
    after_actions:
      - type: message
        content: "Cancelled."
```

---

## Placeholders

Placeholders work in **all** text fields (`content`, `command`, `dialog`, `label`, `title`, `subtitle`).

| Placeholder | Description |
| :--- | :--- |
| `<player>` | Name of the player who clicked the button. |
| `<input:key>` | Submitted value of the input field with the matching `key`. |

---

## Action Buttons

Each entry under `actions:` corresponds to a button. The key must match the dialog type:

| Dialog type | Required keys |
| :--- | :--- |
| `notice` | `ok` |
| `confirmation` | `yes` and `no` |

Button fields:

| Field | Required | Description |
| :--- | :--- | :--- |
| `label` | ✅ | Text shown on the button. Supports MiniMessage. |
| `tooltip` | ❌ | Hover tooltip text. |
| `after_actions` | ❌ | List of [actions](Actions) to run on click. |

---

## Example: Quest Dialog Chain

`dialogs/quests/quest1.yml`

```yaml
title: "⚔ New Quest!"
type: confirmation
can_close_with_escape: true
cooldown: 0
open_command: "quest-start"
open_permission: "adialogapi.dialog.quest"

body:
  - type: text
    content: "The village elder needs your help."
  - type: item
    material: WRITTEN_BOOK
    count: 1
  - type: text
    content: "Will you accept this quest?"

actions:
  "yes":
    label: "✔ Accept"
    tooltip: "Start the quest"
    after_actions:
      - type: command
        command: "give-quest-item <player> WRITTEN_BOOK"
      - type: show_dialog
        dialog: "quests/quest2"
  "no":
    label: "✘ Decline"
    tooltip: "Maybe later"
    after_actions:
      - type: message
        content: "You can take the quest later."
```

`dialogs/quests/quest2.yml`

```yaml
title: "⚔ Quest Started!"
type: notice
can_close_with_escape: true
cooldown: 0
open_command: "" # Opened programmatically by quest1

body:
  - type: text
    content: "You received the quest item!"
  - type: item
    material: WRITTEN_BOOK
    count: 1

actions:
  ok:
    label: "✔ Got it"
    after_actions:
      - type: message
        content: "Good luck, <player>!"
      - type: command
        command: "start-quest-timer <player>"
```