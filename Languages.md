Every user-facing string in dTournaments - messages, GUI text, tooltips, scoreboard lines - is defined in a language file. This makes the plugin fully translatable into any language.

---

## Shipped Languages

| Code | Language |
|---|---|
| `en_us` | English (default) |
| `cs_cz` | Czech |

---

## Selecting a Language

Set the active language in `config.yml`:

```yaml
language: en_us
```

Or switch it at runtime without a restart:

```
/dt language cs_cz
```

Requires the `dtournaments.admin.language` permission.

---

## Adding a Custom Language

1. Navigate to `plugins/dTournaments/lang/`.
2. Copy `en_us.yml` and rename it to your language code, e.g. `de_de.yml`.
3. Translate all the values in the file. Keys must not be changed.
4. Set `language: de_de` in `config.yml` (or use `/dt language de_de`).

---

## Language File Structure

Language files use standard YAML. All values support **MiniMessage** formatting and **legacy `&` color codes**.

```yaml
# Example entries from en_us.yml
prefix: "<dark_gray>[<gold>dTournaments<dark_gray>]"

tournament-started: "{prefix} <green>Tournament <white>{name}</white> has started!"
tournament-ended: "{prefix} <gold>Tournament <white>{name}</white> has ended!"

join-success: "{prefix} <green>You joined <white>{name}</white>."
join-fee-charged: "{prefix} <yellow>Entry fee of <gold>{amount}</gold> has been deducted."
join-insufficient-funds: "{prefix} <red>You need <gold>{amount}</gold> to join this tournament."

gui-title: "<gradient:#ff6b35:#f7931e>Tournaments</gradient>"
gui-no-tournaments: "<gray>No tournaments are currently running."
```

Placeholders like `{name}`, `{amount}`, `{player}` are replaced dynamically and are documented with comments in the language file.

---

## MiniMessage Support

All language strings support the full MiniMessage specification:

- `<red>`, `<gold>`, `<bold>`, `<italic>`, `<underlined>`, `<strikethrough>`, `<obfuscated>`
- `<#rrggbb>` hex colors
- `<gradient:#color1:#color2>text</gradient>`
- `<rainbow>text</rainbow>`
- `<click:run_command:/dt>Click here</click>`
- `<hover:show_text:'Tooltip text'>Hover here</hover>`

Legacy `&` codes (`&a`, `&l`, `&c`, etc.) are also accepted and converted automatically.