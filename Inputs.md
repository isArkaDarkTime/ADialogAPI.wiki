# Input Fields

The optional `inputs:` section lets you collect player input before they confirm the dialog.  
All submitted values are available in `after_actions` via the `<input:key>` placeholder.

---

## Supported Input Types

### `text` - Single-line text field

```yaml
inputs:
  - type: text
    key: "nickname"      # Unique identifier - use as <input:nickname>
    label: "Nickname"    # Label shown above the field
    width: 200           # Field width in pixels (default: 200)
    labeled: true        # Show label (default: true)
    initial_value: ""    # Pre-filled value (default: empty)
    max_length: 24       # Max characters the player can type (default: 32)
```

### `bool` - Checkbox

Returns a custom string depending on whether the box is checked.

```yaml
inputs:
  - type: bool
    key: "receive_announcements"
    label: "Receive server announcements"
    initial_value: "true"   # Checked by default (default: false)
    on_true: "enabled"      # Returned when checked (default: "true")
    on_false: "disabled"    # Returned when unchecked (default: "false")
```

### `number_range` - Numeric slider

Returns the current slider value as a number (shown as integer when the value has no decimals).

```yaml
inputs:
  - type: number_range
    key: "chat_volume"
    label: "Chat notification volume"
    width: 200
    min: 0                # Minimum value (required)
    max: 100              # Maximum value (required)
    initial_value: "50"   # Starting position (default: min)
    step: 5               # Slider increment (default: 1.0)
    suffix: "%s: %s%%"    # Display format - first %s = label, second %s = value
```

### `single_option` - Radio-style option selector

Returns the `id` of the selected option.

```yaml
inputs:
  - type: single_option
    key: "preferred_language"
    label: "Preferred language"
    width: 200
    labeled: true
    options:
      - id: "en"
        label: "English"
      - id: "ru"
        label: "Русский"
      - id: "ua"
        label: "Українська"
```

> Each option can also be a plain string - it will be used as both `id` and `label`.

---

## Accessing Input Values

Use `<input:key>` anywhere in `after_actions` fields (content, command, dialog path, etc.):

```yaml
actions:
  ok:
    label: "✔ Save"
    after_actions:
      - type: message
        content: "Nickname: "
      - type: message
        content: "Volume: %"
      - type: console_command
        command: "set-language  "
```

---

## Full Example - Player Profile Setup

```yaml
title: "✏ Player Profile Setup"
type: notice
can_close_with_escape: true
cooldown: 0
open_command: "setup-profile"
open_permission: "adialogapi.dialog.setup-profile"

body:
  - type: text
    content: "Fill in your profile details below."

inputs:
  - type: text
    key: "nickname"
    label: "Nickname"
    width: 200
    initial_value: ""
    max_length: 24

  - type: bool
    key: "receive_announcements"
    label: "Receive server announcements"
    initial_value: "true"
    on_true: "enabled"
    on_false: "disabled"

  - type: number_range
    key: "chat_volume"
    label: "Chat volume"
    width: 200
    min: 0
    max: 100
    initial_value: "50"
    step: 5
    suffix: "%s: %s%%"

  - type: single_option
    key: "preferred_language"
    label: "Language"
    width: 200
    options:
      - id: "en"
        label: "English"
      - id: "ru"
        label: "Русский"

actions:
  ok:
    label: "✔ Save Profile"
    tooltip: "Save your settings"
    after_actions:
      - type: message
        content: "Profile saved!"
      - type: message
        content: "- Nickname: "
      - type: message
        content: "- Announcements: "
      - type: message
        content: "- Volume: %"
      - type: message
        content: "- Language: "
```