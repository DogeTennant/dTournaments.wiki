Each tournament can use one of two participation modes, configured with the `participation` key.

---

## AUTO

```yaml
participation: AUTO
```

All players online when the tournament starts are **enrolled automatically**. Players who join the server while a tournament is already in progress are also enrolled and receive a notification.

This is the default and requires no player interaction.

---

## MANUAL

```yaml
participation: MANUAL
```

Players must explicitly **click Join** in the Tournaments GUI (`/dt`) to participate. The tournament appears in the GUI as soon as it starts (or as "Upcoming" in advance of a scheduled start).

### Pre-joining

When a tournament hasn't started yet but is visible in the GUI as "Upcoming", players with the `dtournaments.prejoin` permission can click to **pre-join**. When the tournament launches, pre-joined players are automatically enrolled.

---

## Entry Fees

Requires [Vault](https://github.com/MilkBowl/Vault) to be installed.

```yaml
entry-fee: 500.0
```

When a fee is set, the amount is deducted from the player's balance when they join (or are auto-enrolled on tournament start). Players who cannot afford the fee receive a rejection message and are not enrolled.

The fee amount is shown in the tournament's GUI tooltip.

---

## Permission Requirements

```yaml
permission: "mytournament.vip"
```

If a permission node is specified, only players with that permission may join. Players without it receive a rejection message. Leave this field empty (or omit it) for no restriction.

---

## Force-Joining

Admins can bypass participation restrictions with:

```
/dt forcejoin <tournament-id> <player>
/dt forcejoin <tournament-id> all
```

Using `all` force-joins every online player at once. This always bypasses fees and permission requirements.