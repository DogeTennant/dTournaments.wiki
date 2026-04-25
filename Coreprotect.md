dTournaments integrates with [CoreProtect](https://www.spigotmc.org/resources/coreprotect.8631/) to prevent cheating in block-breaking tournaments. When enabled, block breaks on blocks that were **placed by a player** are not counted toward tournament scores.

This prevents players from building a loop of blocks and repeatedly breaking them to farm points.

---

## Requirements

[CoreProtect](https://www.spigotmc.org/resources/coreprotect.8631/) must be installed on the server.

---

## Global Configuration

```yaml
# config.yml
integrations:
  core-protect:
    enabled: true       # Enable the integration globally
    lookup-time: 3600   # How many seconds back to check CoreProtect's log.
                        # Default: 3600 (1 hour). Only blocks placed within
                        # this window are considered "player-placed".
```

---

## Per-Tournament Override

Individual tournaments can enable or disable the integration regardless of the global setting:

```yaml
# In a tournament config file:
core-protect:
  enabled: true    # Force enable for this tournament
# core-protect:
#   enabled: false # Force disable for this tournament
```

Omit the `core-protect` section entirely to inherit the global setting.

---

## How It Works

When a player breaks a block during a `block_break` tournament, dTournaments queries CoreProtect's block history for that block's location within the configured time window. If the block was placed by **any player**, the break is not counted. If the block is natural (world-generated or placed outside the time window), the point is awarded normally.

The lookup is asynchronous and adds minimal overhead.

---

## Notes

- The `lookup-time` window balances anti-cheat thoroughness vs false positives. A shorter window (e.g. 300 seconds) only blocks very recent placements; a longer window (e.g. 86400) catches blocks placed throughout the day.
- CoreProtect must have been logging the world before the blocks were placed - it cannot retroactively know about blocks placed before it was installed.
- This integration only affects the `block_break` objective.