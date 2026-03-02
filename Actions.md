# Action System

Actions are defined under `after_actions` inside each button and run **in order** when the player clicks.  
All text fields support [MiniMessage](https://docs.advntr.dev/minimessage/format.html) and the `<player>` / `<input:key>` placeholders.

---

## Action Types

### `message` - Private message to player

```yaml
- type: message
  content: "Hello, <player>!"
```

---

### `broadcast` - Message to all online players

```yaml
- type: broadcast
  content: "[Server] <player> just confirmed their profile!"
```

---

### `title` - On-screen title

Timing values are in **ticks** (20 ticks = 1 second).

```yaml
- type: title
  title: "✦ Welcome!"
  subtitle: "You clicked Yes, <player>"
  fade_in: 10    # Ticks to fade in
  stay: 60       # Ticks to stay on screen
  fade_out: 15   # Ticks to fade out
```

---

### `sound` - Play a sound for the player

Use sound keys from the [Minecraft wiki](https://minecraft.wiki/w/Sounds.json#Java_Edition_values).

```yaml
- type: sound
  sound: "entity.player.levelup"
  volume: 1.0
  pitch: 1.0
```

---

### `run_command` - Run a command as the player

The player's own permission level applies.

```yaml
- type: run_command
  command: "me chose reward: "
```

---

### `console_command` - Run a command as the console

Full OP permissions. Ideal for economy plugins, permission plugins, etc.

```yaml
- type: console_command
  command: "say <player> completed the actions demo"
```

---

### `show_dialog` - Open another dialog

Provide the relative path inside `dialogs/`, **without** the `.yml` extension.

```yaml
- type: show_dialog
  dialog: "examples/quests/quest2"
```

---

### `give_item` - Give an item to the player

Overflow drops at the player's feet.

```yaml
- type: give_item
  material: GOLDEN_APPLE
  count: 1
```

---

### `take_item` - Remove an item from inventory

Silently ignored if the player doesn't have the item.

```yaml
- type: take_item
  material: BREAD
  count: 1
```

---

### `potion_effect` - Apply a potion effect

- `duration` - in ticks (200 = 10 seconds)
- `amplifier` - `0` = level I, `1` = level II, etc.
- Full effect list: [PaperMC Javadoc](https://jd.papermc.io/paper/1.21.7/org/bukkit/potion/PotionEffectType.html)

```yaml
- type: potion_effect
  effect: SPEED
  duration: 200
  amplifier: 0
```

---

### `xp` - Give experience to the player

```yaml
- type: xp
  amount: 3
  levels: true   # true = whole levels, false = raw XP points
```

---

### `close` - Close the dialog

Buttons already close the dialog on click, but `close` is useful as a standalone action when you want nothing else to happen (e.g. on a "No" button with no side-effects).

```yaml
- type: close
```

---

## Quick Reference

| Type          | Aliases                                   | Required fields                                    | Description                                   |
|:--------------|-------------------------------------------|:---------------------------------------------------|:----------------------------------------------|
| `message`     | `send_message`                            | `content`                                          | Private chat message to the player.           |
| `broadcast`   | `broadcast_message`                       | `content`                                          | Message to all online players.                |
| `title`       | `send_title`                              | `title`, `subtitle`, `fade_in`, `stay`, `fade_out` | On-screen title.                              |
| `sound`       | `play_sound`                              | `sound`, `volume`, `pitch`                         | Plays a sound for the player.                 |
| `command`     | `player_command`, `run_command`, `player` | `command`                                          | Runs a command as the player.                 |
| `console`     | `console_command`                         | `command`                                          | Runs a command as console (full permissions). |
| `show_dialog` | `open_dialog`                             | `dialog`                                           | Opens another dialog by relative path.        |
| `give_item`   | `giveitem`, `give`, `item`                | `material`, `count`                                | Adds items to the player's inventory.         |
| `take_item`   | `takeitem`, `remove_item`                 | `material`, `count`                                | Removes items from the player's inventory.    |
| `effect`      | `potion_effect`, `give_effect`            | `effect`, `duration`, `amplifier`                  | Applies a potion effect.                      |
| `xp`          | `give_xp`, `experience`                   | `amount`, `levels`                                 | Gives XP levels or points.                    |
| `close`       | -                                         | -                                                  | Closes the dialog.                            |

---

## Full Example - All Action Types

See [`dialogs/examples/actions.yml`](../blob/master/src/main/resources/dialogs/examples/actions.yml) in the repository for a runnable demo of every action type combined with every input type.