# Scoreboard

dTournaments shows a live sidebar scoreboard to players who are participating in a tournament.

---

## Enabling / Disabling

```yaml
# config.yml
scoreboard:
  enabled: true
  update-interval: 20   # Ticks between scoreboard refreshes (20 ticks = 1 second)
```

---

## Layout

The scoreboard layout is defined as a list of lines in `config.yml`. Each line supports MiniMessage formatting and a set of built-in placeholders that are resolved at render time.

```yaml
scoreboard:
  layout:
    - ""
    - "<gold><bold>  {tournament_name}  "
    - ""
    - "<gray> Type: <white>{type}"
    - "<gray> Time: <yellow>{time_remaining}"
    - ""
    - "<gold> Top Players"
    - "<yellow> #1 <white>{top1_name} <gray>{top1_score}"
    - "<yellow> #2 <white>{top2_name} <gray>{top2_score}"
    - "<yellow> #3 <white>{top3_name} <gray>{top3_score}"
    - ""
    - "<gray> Your score: <white>{player_score}"
    - "<gray> Your rank:  <gold>#{player_rank}"
    - ""
```

### Scoreboard Placeholders

| Placeholder | Description |
|---|---|
| `{tournament_name}` | Tournament display name |
| `{type}` | `REGULAR` or `CHALLENGE` |
| `{time_remaining}` | Formatted time remaining (e.g. `1h 23m 4s`) |
| `{player_score}` | The viewing player's score |
| `{player_rank}` | The viewing player's current rank |
| `{top1_name}` | 1st place player name |
| `{top1_score}` | 1st place score |
| `{top2_name}` | 2nd place player name |
| `{top2_score}` | 2nd place score |
| `{top3_name}` | 3rd place player name |
| `{top3_score}` | 3rd place score |

Lines can be removed freely to create a more compact layout.

---

## Multiple Simultaneous Tournaments

When more than one tournament is running at the same time, the scoreboard displays the one that is expiring **soonest**. Players will automatically see their most time-critical tournament.

---

## Smart Displacement

If another plugin (e.g. a minigame) applies its own scoreboard to a player, the tournament scoreboard **yields** - it detects the foreign scoreboard and backs off. When the player leaves the minigame and the foreign scoreboard is removed, the tournament scoreboard automatically restores itself.

This means dTournaments plays nicely alongside other scoreboard-using plugins without permanent conflicts.