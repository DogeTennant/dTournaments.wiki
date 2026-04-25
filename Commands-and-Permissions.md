# Commands & Permissions

## Commands

Main command: `/dtournaments`  
Alias: `/dt`

| Command | Permission | Default | Description |
|---|---|---|---|
| `/dt` | `dtournaments.use` | Everyone | Open the Tournaments GUI |
| `/dt help` | `dtournaments.use` | Everyone | Show command list and usage |
| `/dt start <id>` | `dtournaments.admin.start` | OP | Force-start a tournament by its config ID. Bypasses min-players. |
| `/dt stop <id>` | `dtournaments.admin.stop` | OP | Force-stop a currently running tournament |
| `/dt reload` | `dtournaments.admin.reload` | OP | Reload all configs, language files, and schedules |
| `/dt language <code>` | `dtournaments.admin.language` | OP | Switch the active language at runtime without restart |
| `/dt rewards <id>` | `dtournaments.admin.rewards` | OP | Open the item rewards GUI for a tournament |
| `/dt update` | `dtournaments.admin.update` | OP | Force-flush all in-memory scores to the database |
| `/dt clear <id>` | `dtournaments.admin.clear` | OP | Reset all scores in a running tournament |
| `/dt clearplayer <id> <player>` | `dtournaments.admin.clearplayer` | OP | Reset a specific player's score in a running tournament |
| `/dt forcejoin <id> <player\|*>` | `dtournaments.admin.forcejoin` | OP | Force-join a player (or `*` for all online players) |
| `/dt pools` | `dtournaments.admin.reload` | OP | List all pools with their IDs and next scheduled run time |
| `/dt migrate confirm` | `dtournaments.admin.migrate` | OP | Migrate data from SQLite to MySQL (must be on SQLite) |

---

## Permissions

### Player permissions

| Permission | Default | Description |
|---|---|---|
| `dtournaments.use` | `true` (everyone) | Use `/dt` to open the GUI and view tournaments |
| `dtournaments.join` | `true` (everyone) | Join tournaments manually in MANUAL participation mode |
| `dtournaments.prejoin` | `true` (everyone) | Pre-join upcoming tournaments in the GUI |

### Admin permissions

| Permission | Default | Description |
|---|---|---|
| `dtournaments.admin.reload` | `op` | Reload configs and language files; view pool list |
| `dtournaments.admin.start` | `op` | Force-start any tournament |
| `dtournaments.admin.stop` | `op` | Force-stop any running tournament |
| `dtournaments.admin.rewards` | `op` | Manage item rewards via GUI |
| `dtournaments.admin.language` | `op` | Switch language at runtime |
| `dtournaments.admin.migrate` | `op` | Run SQLite → MySQL data migration |
| `dtournaments.admin.update` | `op` | Force database score flush |
| `dtournaments.admin.clear` | `op` | Clear all scores in a tournament |
| `dtournaments.admin.clearplayer` | `op` | Clear a single player's score |
| `dtournaments.admin.forcejoin` | `op` | Force-join players into tournaments |

---

## Setting Custom Aliases

Server owners can define their own command aliases in `plugins/dTournaments/config.yml` or via your server's `commands.yml`:

```yaml
# server/commands.yml
aliases:
  tournament:
    - dtournaments $1-
  t:
    - dt $1-
```