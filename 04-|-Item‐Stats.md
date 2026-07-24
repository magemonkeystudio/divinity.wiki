# Item Stats

Item stat definitions live in `plugins/Divinity/item_stats/`. Each entry has a stable ID, display name, lore format, and usually a capacity. An item can receive stats through item configuration, modules, commands, or generated loot.

## What this page is for

Use this page to choose or extend a stat type. These files define what a stat means and how it is displayed; item and module files decide which items receive the stat.

## Configuration files

- `item_stats/stats.yml` — vanilla-style and general custom stats.
- `item_stats/damage.yml` — damage types and their modifiers.
- `item_stats/defense.yml` — defenses that block damage types.
- `item_stats/hand.yml` — one- and two-handed item types.
- `item_stats/ammo.yml` — projectile/ammunition types.
- `item_stats/sockets.yml` — gem, rune, and essence sockets.

## General and vanilla stats — `stats.yml`

`ARMOR`, `ARMOR_TOUGHNESS`, `BASE_ATTACK_SPEED`, `ATTACK_SPEED`, `KNOCKBACK_RESISTANCE`, `MOVEMENT_SPEED`, and `MAX_HEALTH` are vanilla-style attributes.

Custom general stats are: `AOE_DAMAGE`, `PVP_DAMAGE`, `PVE_DAMAGE`, `DODGE_RATE`, `ACCURACY_RATE`, `BLOCK_RATE`, `BLOCK_DAMAGE`, `CRITICAL_RATE`, `CRITICAL_DAMAGE`, `PVP_DEFENSE`, `PVE_DEFENSE`, `LOOT_RATE`, `DURABILITY`, `PENETRATION`, `VAMPIRISM`, `BURN_RATE`, `SALE_PRICE`, `BLEED_RATE`, `DISARM_RATE`, `RANGE`, `THORNMAIL`, `HEALTH_REGEN`, and `MANA_REGEN`.

## Damage types — `damage.yml`

Built-in damage types are `_vanilla_generic`, `physical`, `magical`, `fire`, `poison`, `water`, and `wind`. A damage type can attach to Minecraft damage causes and can define biome, entity-type, faction, and on-hit modifiers.

## Defense types — `defense.yml`

Built-in defense types are `physical`, `magical`, `fire`, `poison`, `water`, and `wind`. Each defense type blocks matching damage types and applies its configured protection factor.

## Hand types — `hand.yml`

`ONE` marks one-handed items and `TWO` marks two-handed items. Hand type is displayed in item lore and can be used by item rules.

## Ammo types — `ammo.yml`

Supported ammo IDs are `ARROW`, `SNOWBALL`, `EGG`, `FIREBALL`, `WITHER_SKULL`, `SHULKER_BULLET`, `LLAMA_SPIT`, `ENDER_PEARL`, and `EXP_POTION`.

## Socket types — `sockets.yml`

Socket types are `GEM`, `RUNE`, and `ESSENCE`. Gems have `common` and `rare` categories by default; runes and essences use a default category. Socket categories determine tier, name, and empty/filled display.

## Requirements and capacities

Requirements can target player level, class, banned class, item level, module, type, socket, or tier. `capacity: -1` means no configured cap. Percentage-style stats and multipliers should be capped deliberately for balance.
