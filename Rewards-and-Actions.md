## Rewards

Rewards are distributed when a tournament ends. They are defined per-place in the tournament's config and can be supplemented with item rewards via the in-game GUI.

### Command Rewards

```yaml
rewards:
  - place: 1
    commands:
      - "eco give {player} 1000"
      - "broadcast {player} won first place!"
  - place: 2
    commands:
      - "eco give {player} 500"
  - place: 3
    commands:
      - "eco give {player} 250"
```

All commands are executed as the **console**. `{player}` is replaced with the finishing player's username.

You can define as many places as you want. Players who finish outside the defined places receive nothing (unless you add a catch-all or use actions).

### Item Rewards

Item rewards are managed through the in-game GUI:

```
/dt rewards <tournament-id>
```

Requires the `dtournaments.admin.rewards` permission. The GUI lets you set items for each place directly from your inventory. Item rewards are stored separately from the config YAML and stack with command rewards - a player in 1st place receives both.

---

## Actions

Actions are strings executed at specific points in a tournament's lifecycle. They are more flexible than the built-in broadcast messages and support multiple dispatch targets.

### Action Prefixes

| Prefix | Effect | Example |
|---|---|---|
| `broadcast` | Server-wide broadcast | `broadcast <gold>A tournament has started!` |
| `msg <player>` | Private message to a player | `msg {player} <green>You joined!` |
| `console` | Run as console | `console give {player} diamond 1` |
| `player-cmd <player>` | Run as the player | `player-cmd {player} spawn` |

### Available Placeholders in Actions

| Placeholder | Available in | Value |
|---|---|---|
| `{player}` | `on-join`, `on-end` | The joining player (on-join) or winner (on-end) |
| `{winner}` | `on-end` | Winner's username |
| `{score}` | `on-end` | Winner's final score |
| `{name}` | All events | Tournament display name |

### Configuration

```yaml
actions:
  on-join:
    - "msg {player} <green>Welcome to <white>{name}</white>!"
  on-start:
    - "broadcast <green><bold>⚔ A new tournament has started!"
    - "console title @a times 20 60 20"
  on-end:
    - "broadcast <gold><bold>{winner}</bold> <yellow>won <white>{name}</white> with {score} points!"
    - "console give {winner} totem_of_undying 1"
```

### Built-in Messages vs Actions

dTournaments also has **built-in server messages** that work independently of actions (and don't require `/broadcast` or `/msg` commands on your server):

```yaml
# config.yml
messages:
  broadcast-start: true   # Announce tournament start server-wide
  broadcast-end: true     # Announce winner on tournament end
  notify-join: true       # Notify individual players when auto-enrolled
```

Both built-in messages and action strings can be active at the same time, or you can disable the built-in messages and rely entirely on actions.