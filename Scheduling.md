Tournaments and pools can run on a fully automatic schedule. Configure it under the `schedule` section of any tournament or pool config.

---

## Schedule Types

| Type | Description | Required fields |
|---|---|---|
| `HOURLY` | Repeats every N hours | `interval` |
| `DAILY` | Runs once per day at a set time | `time` |
| `WEEKLY` | Runs once per week on a specific day | `time`, `day` |
| `MONTHLY` | Runs once per month on a specific date | `time`, `day-of-month` |
| `SPECIFIC` | Runs once at an exact date and time | `time` (as `"yyyy-MM-dd HH:mm"`) |

---

## Configuration

```yaml
schedule:
  enabled: true

  type: DAILY       # HOURLY, DAILY, WEEKLY, MONTHLY, SPECIFIC

  # For DAILY, WEEKLY, MONTHLY: HH:mm in 24-hour format.
  # For SPECIFIC: "yyyy-MM-dd HH:mm"
  time: "20:00"

  # HOURLY only: run every N hours.
  # e.g. interval: 5 = every 5 hours, starting at whatever time the server loaded
  interval: 1

  # WEEKLY only: MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
  # day: MONDAY

  # MONTHLY only: day of the month. Use 1–28 to avoid issues with shorter months.
  # day-of-month: 1
```

---

## Timezone

The timezone used for all schedule calculations is set globally in `config.yml`:

```yaml
timezone: system    # Follows the server's JVM timezone
# timezone: Europe/Prague
# timezone: America/New_York
# timezone: UTC
```

Use any valid [Java ZoneId](https://docs.oracle.com/en/java/docs/api/java.base/java/time/ZoneId.html). `system` is the default and uses the timezone of the machine running the server.

---

## Minimum Players

A tournament will be skipped (not started) if fewer than the required number of players are online:

```yaml
# Per-tournament override:
min-players: 2    # require at least 2 players

# Or in config.yml globally:
min-players: 1    # 0 or 1 = no minimum
```

When a scheduled tournament is skipped due to low player count, a console message is logged. The tournament reschedules for its next normal slot.

`/dt start <id>` always bypasses the minimum player check.

---

## Schedule Persistence

Next-run timestamps are stored in the database. If the server restarts, the scheduler resumes from where it left off rather than resetting all timers. Tournaments whose scheduled time passed while the server was offline will fire on next startup.