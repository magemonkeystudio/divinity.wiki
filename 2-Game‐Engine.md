# Game Engine

Main file: `plugins/Divinity/engine.yml`

## What this page is for

This page explains the engine-wide rules that affect every item and combat interaction. Use module pages for feature-specific behavior and `item_stats/` for stat definitions.

## Configuration files

- `engine.yml` — packets, compatibility, performance, attributes, combat, and lore formatting.
- `item_stats/*.yml` — the available stat, damage, defense, hand, ammo, and socket types.
- `config.yml` — global tiers, item groups, and module loading.

## Compatibility

The `compatibility` section selects integrations for player levels, player classes, and mob levels. Set these to the plugins actually installed on the server; otherwise leave the integration disabled or use the supported default.

## Attributes

The `attributes` section controls whether custom attributes affect mobs and off-hand items, whether players may hold items whose requirements they do not meet, and whether item flags are hidden. Durability behavior is configured here as well.

## Combat

The `combat` section contains the global combat choices:

- legacy or current combat formula;
- shield block bonuses and cooldown;
- vanilla sweep attack behavior;
- fishing-hook and bow melee behavior;
- attack-cooldown damage modifier;
- maximum targeting distance for actions and skills.

Change one combat rule at a time and test PvE, PvP, shields, and ranged weapons after reload.

## Packets and performance

Packet handling enables visual/performance features such as colored item glow and reduced combat particles. Entity-stat bonus updates are periodic; lower intervals can feel more responsive but cost more work.

## Item lore

The `lore` section controls separators, positive/negative colors, damage ranges, charges, requirements, enchantment display, and durability formats. Most servers only need to change the formatting strings, not the underlying stat behavior.

## Legacy Support
If Divinity is about to hinder your vanilla experience, turn seperated features like `legacy.vanilla-entity-stats` or `legacy.vanilla-item-stats` to override the plugins behavior