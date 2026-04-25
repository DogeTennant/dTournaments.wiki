dTournaments stores all tournament data, player scores, statistics, and schedule state persistently in a database. Two storage backends are supported.

---

## SQLite (Default)

Zero configuration required. A `data.db` file is created automatically at `plugins/dTournaments/data.db`.

```yaml
# config.yml
storage:
  type: sqlite
  table-prefix: ""   # Optional prefix for all table names, e.g. "dt_"
```

SQLite is recommended for most servers. It requires no external software and has no performance issues for typical tournament workloads.

---

## MySQL

```yaml
# config.yml
storage:
  type: mysql
  table-prefix: ""
  mysql:
    host: localhost
    port: 3306
    database: dtournaments
    username: root
    password: ''
    pool-size: 10
    connection-timeout: 30000   # milliseconds
    max-lifetime: 1800000       # milliseconds
```

MySQL uses **HikariCP** for connection pooling, bundled inside the plugin JAR. Adjust `pool-size` based on your server's concurrency needs (10 is sufficient for most servers).

---

## Migrating from SQLite to MySQL

1. Ensure MySQL credentials are configured in `config.yml` (but `type` is still `sqlite`).
2. Run `/dt migrate confirm` in-game or from console.
3. The plugin copies all data from SQLite to MySQL.
4. Change `storage.type` to `mysql` in `config.yml`.
5. Restart the server (or run `/dt reload`).

The SQLite file is not deleted automatically - it remains as a backup.

> **Important:** Migration only works in the SQLite → MySQL direction. Run it before switching.

---

## Table Prefix

Use `table-prefix` if dTournaments shares a database with other plugins and you want to avoid table name conflicts:

```yaml
storage:
  table-prefix: "dt_"   # Tables will be named dt_tournaments, dt_scores, etc.
```

---

## What is Stored

| Data | Description |
|---|---|
| Tournament records | ID, config ID, state, start time, end time |
| Player scores | Per-player scores per tournament run |
| Player stats | All-time wins, participations, cumulative score |
| Schedule state | Next run timestamps for each scheduled tournament/pool |
| Rotation indices | Round-robin position for pool rotations |
| Pre-join lists | Players who pre-joined upcoming MANUAL tournaments |