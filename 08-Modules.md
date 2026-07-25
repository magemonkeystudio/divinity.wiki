# 08 - Modules

Every module has a `settings.yml` file. Content is beside it when the module supports content files.

## Module directory

| Page | Module | Main content |
|---|---|---|
| [Active Items](Active-Items.md) | use-on-click items | `items/` |
| [Arrows](Arrows.md) | custom projectiles | `items/` |
| [Classes](Classes.md) | classes and progression | `classes/`, `aspects.yml`, `leveling.yml`, `combo.yml` |
| [Combat Log](Combat-Log.md) | combat messages and logging | settings only |
| [Consumables](Consumables.md) | food and potions | `items/` |
| [Custom Items](Custom-Items.md) | static items | `items/` |
| [Dismantle](Dismantle.md) | break items into results | `items/`, `source/` |
| [Drops](Drops.md) | mob drop tables | `mobs/`, `tables/` |
| [Essences](Essences.md) | essence socketing | `items/`, `merchant.yml` |
| [Extractor](Extractor.md) | remove sockets | `items/` |
| [Fortify](Fortify.md) | fortification stones | `items/` |
| [Gems](Gems.md) | gem socketing | `items/`, `merchant.yml` |
| [Identify](Identify.md) | reveal generated item stats | `items/`, `tomes/` |
| [Item Generator](Item-Generator.md) | procedural items | `items/` |
| [Item Hints](Item-Hints.md) | hints and glow | settings only |
| [Loot](Loot.md) | loot containers | settings only |
| [Magic Dust](Magic-Dust.md) | improve socket rates | `items/` |
| [Money](Money.md) | money items | `items/` |
| [Party](Party.md) | party play | settings only |
| [Sell](Sell.md) | sell GUI | settings only |
| [Refine](Refine.md) | refine item stats | `items/` |
| [Repair](Repair.md) | repair durability | `items/` |
| [Runes](Runes.md) | rune socketing | `items/`, `merchant.yml` |
| [Sets](Sets.md) | set bonuses | `items/` |
| [Soulbound](Soulbound.md) | binding and trading | settings only |

## Administrator rollout

- Enable and configure one module at a time on staging.
- Back up the plugin data folder and representative player inventories before changing item IDs, drop tables, socket rules, or failure behavior.
- Verify dependencies and permission nodes from each module page.
- Use module reloads for isolated content changes; restart after engine, storage, compatibility, or module-loading changes.
- Test success, failure, full-inventory, disconnect, death, and restart behavior before production use.

The shared command and permission model is documented in [06 - Commands and Permissions](06-Commands-and-Permissions.md).
