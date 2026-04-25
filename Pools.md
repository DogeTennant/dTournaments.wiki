# Tournament Pools

A **pool** groups multiple tournament configurations under a single schedule. Each time the schedule fires, the pool picks one tournament from its member list and launches it. This is ideal for "Daily Tournament" slots that rotate through different activities automatically.

Pool configs live in `plugins/dTournaments/pools/`. The file name (without `.yml`) is the pool's internal ID.

---

## Configuration Reference

```yaml
# Displayed in the GUI and upcoming boss bar.
display-name: "<gold>Daily Tournament"

# How to pick the next tournament:
# RANDOM:   Pick a random member each time.
# ROTATION: Cycle through members in order (round-robin). Survives server restarts.
mode: RANDOM

# List of tournament config IDs (file names without .yml).
# The member tournaments should have schedule.enabled: false -
# the pool controls when they run.
members:
  - daily_mining
  - daily_fishing
  - daily_pvp

schedule:
  enabled: true
  type: DAILY
  time: "20:00"
  interval: 1       # HOURLY only: repeat every N hours
  # day: MONDAY     # WEEKLY only
  # day-of-month: 1 # MONTHLY only

# How many minutes before the scheduled start to show this pool in the GUI as upcoming.
# -1 = use global default from config.yml; 0 = never show as upcoming
upcoming-show-minutes: -1
```

---

## Notes

- **Rotation indices persist.** When using `ROTATION` mode, the current position in the rotation is saved to the database, so a server restart does not reset it.
- **Member tournaments can still be started manually.** Running `/dt start daily_mining` launches that tournament immediately regardless of the pool schedule.
- **The GUI shows a pool slot as "Upcoming"** a configurable number of minutes before its scheduled run, with a tooltip noting how many possible tournaments it could be.
- **Entry fees**: If a pool's selected tournament has an entry fee, it is shown in the GUI tooltip with "May require an entry fee" since the specific tournament isn't known until launch time.