# Notifications

dTournaments notifies players through boss bars, titles, action bars, sounds, and built-in broadcast messages.

---

## Boss Bar (Active Tournament)

A boss bar is displayed to all participants while a tournament is running. It shows the tournament name, remaining time, and - by default - its progress decreases as the timer counts down.

### Global defaults (`config.yml`)

```yaml
messages:
  boss-bar:
    color: GREEN          # PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE
    overlay: PROGRESS     # PROGRESS, NOTCHED_6, NOTCHED_10, NOTCHED_12, NOTCHED_20
    start-duration: 0     # Seconds before the start-announcement title hides.
                          # 0 = keep showing it for the whole tournament
    progress: true        # Decrease the bar as time runs out
```

### Per-tournament overrides

Any of these can be overridden in an individual tournament's config:

```yaml
notifications:
  boss-bar:
    color: RED
    overlay: NOTCHED_10
    start-duration: 10    # Hide the start message after 10s, keep the timer bar
```

---

## Upcoming Tournament Boss Bar

A separate boss bar appears before a scheduled tournament starts, counting down to the start time.

```yaml
# config.yml
messages:
  upcoming-boss-bar:
    enabled: true
    color: YELLOW
    overlay: PROGRESS     # Bar decreases as the start time approaches
```

How far in advance it appears is controlled by `upcoming-show-minutes` (globally in `config.yml`, or per-tournament/pool in their own config).

---

## Title & Action Bar

On tournament start, a title screen announcement is shown by default. Action bar notifications are sent when a player's rank changes.

```yaml
# Per-tournament
notifications:
  on-start:
    boss-bar: true
    title: true
    action-bar: false
  rank-change:
    action-bar: true    # Notify players when they move up or down in the standings
```

---

## Sounds

```yaml
# config.yml
messages:
  sounds:
    countdown: true   # 3-2-1 note-block beeps before tournament start
    end: true         # Fanfare sound when a tournament ends
```

Both sounds are played server-wide and can be independently toggled.
