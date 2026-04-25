# GUI

The Tournaments GUI is opened with `/dt`. It shows all currently running tournaments and upcoming scheduled tournaments in an interactive inventory interface.

---

## Overview

Each tournament appears as a **named item** in the GUI. Hovering over it shows a live tooltip with:

- Tournament type (Regular / Challenge)
- Time remaining
- Current participant count
- Your personal score and rank
- Top 10 leaderboard
- Description
- Entry fee (if applicable)
- Time until start (if upcoming)

The tooltip updates on a configurable interval - it is never stale.

---

## Interacting with Tournaments

Depending on the participation mode and tournament state:

| State | What clicking does |
|---|---|
| Running, AUTO participation | Nothing - you're already in it |
| Running, MANUAL participation | Joins the tournament |
| Running, MANUAL, already joined | Leaves the tournament |
| Upcoming, MANUAL participation | Pre-joins the tournament |
| Upcoming, AUTO participation | No interaction (auto-enroll on start) |

---

## Update Interval

```yaml
# config.yml
gui:
  update-interval: 40   # Ticks between GUI refreshes for open inventories
                        # 40 ticks = 2 seconds
```

---

## No Active Tournaments

When no tournaments are running and none are upcoming, the GUI shows a placeholder item with a configurable "no tournaments" message (defined in the language file).

---

## Customisation

All text shown in the GUI - item names, lore lines, button text - is defined in the language file (`lang/en_us.yml`) and fully editable. MiniMessage and legacy color codes are supported everywhere.