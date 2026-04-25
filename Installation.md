# Installation

## Requirements

| Requirement | Version |
|---|---|
| [Paper](https://papermc.io/downloads/paper) (or a Paper fork) | **26.1+** |
| Java | **21+** |

dTournaments does **not** work on Spigot - it requires Paper's API.

---

## Installation Steps

1. Download the latest `dTournaments.jar` from the [Releases](../../releases) page.
2. Place it in your server's `plugins/` directory.
3. Start (or restart) the server.
4. The plugin will generate its default configuration files at `plugins/dTournaments/`.
5. Edit `config.yml` and the example tournament at `tournaments/example.yml` to suit your server.
6. Run `/dt reload` to apply any changes without restarting.

---

## Soft Dependencies

These plugins are entirely optional. If they are present, dTournaments will hook into them automatically.

| Plugin | What it enables |
|---|---|
| [Vault](https://github.com/MilkBowl/Vault) | Entry fees deducted from players, economy command rewards |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | 30+ placeholders for scoreboards, holograms, and other plugins |
| [CoreProtect](https://www.spigotmc.org/resources/coreprotect.8631/) | Anti-farm: ignores player-placed blocks in block break tournaments |
| [mcMMO](https://www.spigotmc.org/resources/official-mcmmo-original-author-returns.64348/) | Unlocks the `mcmmo_xp` objective |
| [Jobs Reborn](https://www.spigotmc.org/resources/jobs-reborn.4216/) | Unlocks the `jobs_xp` objective |
| [MythicMobs](https://www.spigotmc.org/resources/mythicmobs.5702/) | Unlocks the `mythicmob_kill` objective |
| [AuraSkills](https://www.spigotmc.org/resources/auraskills.81069/) | Unlocks the `auraskills_xp` objective |
| [CrazyCrates](https://www.spigotmc.org/resources/crazycrates.17743/) | Unlocks the `crazy_crates_open` objective |

None of these are required for the plugin to work. Simply install only the ones your server uses.

---

## Generated File Structure

```
plugins/dTournaments/
├── config.yml          ← Global settings
├── lang/
│   ├── en_us.yml       ← English (default)
│   └── cs_cz.yml       ← Czech
├── tournaments/
│   └── example.yml     ← Example tournament - copy to create your own
├── pools/
│   └── example__1_.yml ← Example pool
├── rewards/            ← Item reward data, managed via /dt rewards GUI
└── data.db             ← SQLite database (if using SQLite storage)
```

---

## First Tournament

Once the plugin is installed, copy `tournaments/example.yml` and rename it. The file name (without `.yml`) becomes the tournament's internal ID used in commands like `/dt start <id>`.

See [Tournament Configuration](Tournament-Configuration) for the full YAML reference.
