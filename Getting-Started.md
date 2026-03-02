# Getting Started

## Requirements

- **Paper** (or a Paper fork) **1.21+**
- Java 17+

## Installation

1. Download the latest `ADialogAPI.jar` from the [Releases](../../releases) page.
2. Place it into your server's `plugins/` folder.
3. Start (or restart) the server.
4. The plugin will generate the following structure automatically:

```
plugins/ADialogAPI/
├── config.yml          # Global settings (language, debug)
└── dialogs/            # Place your dialog .yml files here
    └── examples/       # Pre-bundled example dialogs
```

## Configuration (`config.yml`)

```yaml
# Plugin language (en / ru)
language: en

# Print extra debug info to console
debug: false
```

## Quick Start - Your First Dialog

1. Create a file at `plugins/ADialogAPI/dialogs/welcome.yml`.
2. Paste in the minimal template below.
3. Run `/adialogapi reload` in-game.
4. Test it with `/mydialog` (the command you registered).

```yaml
title: "<gold><bold>✦ My First Dialog!"
type: notice
can_close_with_escape: false
cooldown: 0
open_command: "mydialog"
open_permission: ""

body:
  - type: text
    content: "<gray>Hello, <yellow><player></yellow>! It's my first dialog!"

actions:
  ok:
    label: "<green>✔ Cool!"
    after_actions:
      - type: message
        content: "<green>Good luck!"
```

## Next Steps

- Learn about all YAML options in [Creating Dialogs](Creating-Dialogs).
- Add interactive input fields via [Input Fields](Inputs).
- Trigger commands, sounds, and more with the [Action System](Actions).