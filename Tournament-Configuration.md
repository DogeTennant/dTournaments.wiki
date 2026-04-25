# Objectives

An objective defines what players need to do to earn points in a tournament. Set it with the `objective` key in your tournament config, and customise behaviour with `objective-options`.

---

## Built-in Objectives

These are always available regardless of installed plugins.

### `block_break` - Break Blocks

Players earn 1 point per block broken.

```yaml
objective: block_break
objective-options:
  block-filter: []   # empty = all blocks
                     # e.g. [STONE, COAL_ORE, DEEPSLATE_COAL_ORE]
```

> **Note:** Pair with CoreProtect to prevent farming (see [CoreProtect Integration](CoreProtect)).

---

### `block_place` - Place Blocks

Players earn 1 point per block placed.

```yaml
objective: block_place
objective-options:
  block-filter: []   # empty = all blocks
```

---

### `mob_kill` - Kill Mobs

Players earn 1 point per mob killed.

```yaml
objective: mob_kill
objective-options:
  mob-filter: []     # empty = all mobs
                     # e.g. [ZOMBIE, SKELETON, CREEPER]
                     # Use Bukkit EntityType names
```

---

### `player_kill` - Kill Players

Players earn 1 point per player killed (PvP).

```yaml
objective: player_kill
```

---

### `kill_boss` - Kill Bosses

Players earn 1 point per boss kill. Counts wither, ender dragon, and elder guardian by default.

```yaml
objective: kill_boss
objective-options:
  boss-filter: []    # empty = all bosses
                     # e.g. [WITHER, ENDER_DRAGON]
```

---

### `damage_dealt` - Deal Damage

Players earn points equal to the damage dealt to any entity.

```yaml
objective: damage_dealt
```

---

### `jump` - Jumping

Players earn 1 point per jump.

```yaml
objective: jump
```

---

### `distance` - Distance Traveled

Players earn 1 point per block of horizontal movement (only counts full block transitions to avoid spam).

```yaml
objective: distance
```

---

### `sneak` - Sneaking

Players earn 1 point each time they toggle sneak on.

```yaml
objective: sneak
```

---

### `shoot` - Shooting

Players earn 1 point per successful bow hit on an entity.

```yaml
objective: shoot
```

---

### `fish` - Fishing

Players earn 1 point per fish caught.

```yaml
objective: fish
```

---

### `craft` - Crafting

Players earn 1 point per item crafted.

```yaml
objective: craft
objective-options:
  item-filter: []    # empty = all crafted items
                     # e.g. [BREAD, STONE_PICKAXE]
```

---

### `enchant` - Enchanting

Players earn 1 point per item enchanted at an enchanting table.

```yaml
objective: enchant
```

---

### `tame` - Taming

Players earn 1 point per animal tamed.

```yaml
objective: tame
```

---

### `breed` - Breeding

Players earn 1 point per successful animal breeding.

```yaml
objective: breed
```

---

### `villager_trade` - Villager Trading

Players earn 1 point per completed villager trade.

```yaml
objective: villager_trade
```

---

### `item_pickup` - Item Pickup

Players earn 1 point per item stack picked up.

```yaml
objective: item_pickup
objective-options:
  item-filter: []    # empty = all items
                     # e.g. [DIAMOND, EMERALD]
```

---

### `xp_gain` - Vanilla XP Gain

Players earn points equal to the vanilla XP orbs collected.

```yaml
objective: xp_gain
```

---

### `level_up` - Vanilla Level Up

Players earn 1 point per vanilla XP level gained.

```yaml
objective: level_up
```

---

## External Objectives

These are only available if the corresponding plugin is installed. They are registered automatically when their plugin is detected.

---

### `mcmmo_xp` - mcMMO XP Gain

Requires: **mcMMO**

Players earn points equal to the raw mcMMO XP gained.

```yaml
objective: mcmmo_xp
objective-options:
  skill: ANY         # ANY = all skills, or a specific skill name e.g. MINING, FISHING, SWORDS
```

---

### `jobs_xp` - Jobs Reborn XP Gain

Requires: **Jobs Reborn**

Players earn points equal to the Jobs XP gained.

```yaml
objective: jobs_xp
objective-options:
  job: ANY           # ANY = all jobs, or a specific job name e.g. Miner, Woodcutter
```

---

### `mythicmob_kill` - MythicMob Kill

Requires: **MythicMobs**

Players earn 1 point per MythicMob killed.

```yaml
objective: mythicmob_kill
objective-options:
  mob-filter: []     # empty = all MythicMobs
                     # e.g. [SkeletonKing, ZombieHorde]
                     # Use MythicMobs internal names
```

---

### `auraskills_xp` - AuraSkills XP Gain

Requires: **AuraSkills**

Players earn points equal to AuraSkills XP gained.

```yaml
objective: auraskills_xp
objective-options:
  skill: ANY         # ANY = all skills, or a specific skill name e.g. farming, mining
```

---

### `crazy_crates_open` - CrazyCrates Opening

Requires: **CrazyCrates**

Players earn 1 point per crate opened.

```yaml
objective: crazy_crates_open
objective-options:
  crate-filter: []   # empty = all crates
                     # e.g. [Legendary, Daily]
                     # Use CrazyCrates crate names
```

---

## Custom Objectives (Developer API)

You can register your own objectives from another plugin using the [Developer API](Developer-API).