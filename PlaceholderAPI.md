dTournaments registers a PlaceholderAPI expansion when PlaceholderAPI is installed. All placeholders use the identifier `dtournaments`.

---

## Active-Tournament Shortcuts

These resolve against the tournament expiring **soonest**. Ideal for servers that run one tournament at a time, or for scoreboards and holograms that should show the most immediate tournament.

| Placeholder | Returns |
|---|---|
| `%dtournaments_active_count%` | Number of currently running tournaments |
| `%dtournaments_active_name%` | Display name of the first active tournament |
| `%dtournaments_active_type%` | `REGULAR` or `CHALLENGE` |
| `%dtournaments_active_time_remaining%` | Formatted time (e.g. `1h 23m 4s`) |
| `%dtournaments_active_time_remaining_seconds%` | Raw seconds remaining |
| `%dtournaments_active_participants%` | Participant count |
| `%dtournaments_active_player_score%` | Requesting player's current score |
| `%dtournaments_active_player_rank%` | Requesting player's rank number |
| `%dtournaments_active_is_participating%` | `yes` or `no` |
| `%dtournaments_active_top1_name%` | 1st place player's name |
| `%dtournaments_active_top1_score%` | 1st place player's score |
| `%dtournaments_active_top<N>_name%` | Nth place player's name |
| `%dtournaments_active_top<N>_score%` | Nth place player's score |

When no tournament is running, numeric placeholders return `-` and `is_participating` returns `no`.

---

## Per-Tournament Placeholders

Replace `<id>` with the tournament's config file name (without `.yml`).

For example, if your tournament file is `daily_mining.yml`, use `daily_mining` as the ID.

| Placeholder | Returns |
|---|---|
| `%dtournaments_is_active_<id>%` | `true` or `false` |
| `%dtournaments_name_<id>%` | Display name |
| `%dtournaments_type_<id>%` | `REGULAR` or `CHALLENGE` |
| `%dtournaments_participants_<id>%` | Participant count |
| `%dtournaments_time_remaining_<id>%` | Formatted time remaining |
| `%dtournaments_time_remaining_seconds_<id>%` | Raw seconds remaining |
| `%dtournaments_player_score_<id>%` | Player's score |
| `%dtournaments_player_rank_<id>%` | Player's rank |
| `%dtournaments_is_participating_<id>%` | `yes` or `no` |
| `%dtournaments_top<N>_name_<id>%` | Nth place player's name |
| `%dtournaments_top<N>_score_<id>%` | Nth place player's score |

`is_active`, `name`, and `type` work even when the tournament is not currently running. The others return `-` when the tournament is not active.

---

## All-Time Player Stats

These are loaded asynchronously from the database and cached for **5 minutes** per player to avoid database strain. The first request may return `-` while the cache is being populated.

| Placeholder | Returns |
|---|---|
| `%dtournaments_alltime_wins%` | Total tournament wins for the player |
| `%dtournaments_alltime_participations%` | Total tournaments entered |
| `%dtournaments_alltime_score%` | Cumulative score across all tournaments |

---

## Examples

```
# Hologram showing the current tournament
%dtournaments_active_name%
Time: %dtournaments_active_time_remaining%
#1 %dtournaments_active_top1_name% — %dtournaments_active_top1_score%
Your rank: #%dtournaments_active_player_rank%

# Scoreboard line for a specific tournament called "daily_pvp"
KD Tournament: %dtournaments_player_score_daily_pvp% kills

# Player's all-time stats on a hologram
Wins: %dtournaments_alltime_wins%
Entered: %dtournaments_alltime_participations% tournaments
```
