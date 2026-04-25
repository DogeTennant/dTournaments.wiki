# Tournament Configuration

Each tournament lives in its own `.yml` file inside `plugins/dTournaments/tournaments/`. The file name (without `.yml`) is the tournament's **internal ID**, used by commands like `/dt start <id>`.

Copy `example.yml` to create a new tournament. Fields marked **optional** can be omitted to use the global default or disable the feature.

---

## Full Reference

```yaml
# 
# Basic Info
# 

# Displayed in the GUI, boss bar, and messages.
# Supports MiniMessage and legacy color codes.
display-name: "<gold>Daily Block Breaking"

# Shown in the GUI tooltip.
description: "Break as many blocks as you can before time runs out!"

# 
# Type
# 

# REGULAR:   Player with the highest score when the timer expires wins.
# CHALLENGE: First player(s) to reach the goal score win.
type: REGULAR

# 
# Objective
# 

# The thing players need to do to earn points.
# See the Objectives page for all available IDs and their options.
objective: block_break

# Objective-specific options. Keys vary by objective.
objective-options:
  block-filter: []   # empty = all blocks; e.g. [STONE, COAL_ORE]

# 
# Duration & Challenge settings
# 

# How long the tournament runs, in seconds.
# Used when there is no schedule, or as the duration when a scheduled run fires.
duration: 3600

# Only relevant when type is CHALLENGE.
challenge:
  goal: 500           # Score players must reach to complete the challenge.
  max-completers: 1   # How many players can complete it before the tournament ends.
                      # Set to 0 for unlimited completers (everyone who reaches goal wins).

# 
# Participation
# 

# AUTO:   All online players are enrolled automatically on start.
#         Players who join mid-tournament are also enrolled and notified.
# MANUAL: Players must click Join in the /dt GUI.
participation: AUTO

# Optional: permission node a player needs in order to participate.
# Leave empty (or omit) for no requirement.
permission: ""

# Entry fee. Requires Vault. Players who cannot afford it are rejected.
# Set to 0.0 (or omit) to disable.
entry-fee: 0.0

# 
# World & Player Restrictions
# 

# Progress is NOT tracked for players currently in these worlds.
worlds-blacklist: []

# Minimum players online for the tournament to auto-start.
# -1 = use global min-players from config.yml
#  0 or 1 = no minimum
#  2+ = require at least N players online
min-players: -1

# 
# GUI: Upcoming Visibility
# 

# How many minutes before start to show this tournament in the GUI as "Upcoming".
# -1 = use global upcoming-show-minutes from config.yml
#  0 = never show as upcoming
# 60 = show it 1 hour before its scheduled start
upcoming-show-minutes: -1

# 
# Schedule
# 

schedule:
  enabled: false

  # HOURLY, DAILY, WEEKLY, MONTHLY, SPECIFIC
  type: DAILY

  # For DAILY / WEEKLY / MONTHLY: HH:mm in 24-hour format.
  # For SPECIFIC: "yyyy-MM-dd HH:mm"
  time: "20:00"

  # HOURLY only: repeat every N hours. e.g. interval: 5 = every 5 hours.
  interval: 1

  # WEEKLY only: day of the week.
  # day: MONDAY

  # MONTHLY only: day of the month (1–28 recommended).
  # day-of-month: 1

# 
# Rewards
# 

# Commands run as console when the tournament ends.
# {player} is replaced with the winner's username.
# Item rewards can also be added via the /dt rewards <id> GUI.
rewards:
  - place: 1
    commands:
      - "eco give {player} 1000"
  - place: 2
    commands:
      - "eco give {player} 500"
  - place: 3
    commands:
      - "eco give {player} 250"

# 
# Actions
# 

# Strings executed at specific tournament lifecycle events.
# Prefixes:
#   broadcast           → server-wide broadcast
#   msg <player>        → private message to a player
#   console             → run as console
#   player-cmd <player> → run as the player
#
# {player}  → the triggering player (on-join) or winner (on-end)
# {winner}  → winner's name (on-end)
# {score}   → winner's final score (on-end)
# {name}    → tournament display name
actions:
  on-join:
    - "msg {player} <green>You joined the tournament!"
  on-start:
    - "broadcast <green><bold>A new tournament has started! Use /dt to view it."
  on-end:
    - "broadcast <gold><bold>{winner} <yellow>won the tournament with {score} points!"

# 
# Notifications (all optional - omit to use global config.yml defaults)
# 

notifications:
  on-start:
    boss-bar: true    # Show the boss bar when the tournament starts
    title: true       # Show a title screen announcement
    action-bar: false # Show an action bar message

  boss-bar:
    color: ""         # Leave empty for the global default (GREEN)
                      # Options: PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE
    overlay: ""       # Leave empty for global default (PROGRESS)
                      # Options: PROGRESS, NOTCHED_6, NOTCHED_10, NOTCHED_12, NOTCHED_20
    start-duration: -1  # Seconds before the start-announcement boss bar hides.
                        # -1 = use global default; 0 = keep it shown persistently

  rank-change:
    action-bar: true  # Notify a player via action bar when their rank changes

# 
# CoreProtect (optional - omit to use global config.yml setting)
# 

# When enabled, block breaks on blocks that were placed by players are
# not counted. Prevents players from farming a block loop for points.
# Requires CoreProtect to be installed.
# core-protect:
#   enabled: true
```

---

## Tips

- **Multiple tournaments can run simultaneously.** Each has its own scoreboard, boss bar, and GUI entry.
- **The file name is the ID.** Name your file `daily_mining.yml` and start it with `/dt start daily_mining`.
- **Pools override individual schedules.** If a tournament is a member of a pool, disable its own schedule (`schedule.enabled: false`) and let the pool control timing.
- **MiniMessage** is fully supported in `display-name` and `description`. Use `<gradient:#ff6b35:#f7931e>` for gradients, `<bold>`, `<rainbow>`, etc. Legacy `&` codes also work.