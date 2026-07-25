# 08 - Modules

Every module has a `settings.yml` file. Content is beside it when the module supports content files.

## Module directory

| Page | Module | Main content |
|---|---|---|
| [Active Items](https://github.com/magemonkeystudio/divinity/wiki/Active-Items) | use-on-click items | `items/` |
| [Arrows](https://github.com/magemonkeystudio/divinity/wiki/Arrows) | custom projectiles | `items/` |
| [Classes](https://github.com/magemonkeystudio/divinity/wiki/Classes) | classes and progression | `classes/`, `aspects.yml`, `leveling.yml`, `combo.yml` |
| [Combat Log](https://github.com/magemonkeystudio/divinity/wiki/Combat-Log) | combat messages and logging | settings only |
| [Consumables](https://github.com/magemonkeystudio/divinity/wiki/Consumables) | food and potions | `items/` |
| [Custom Items](https://github.com/magemonkeystudio/divinity/wiki/Custom-Items) | static items | `items/` |
| [Dismantle](https://github.com/magemonkeystudio/divinity/wiki/Dismantle) | break items into results | `items/`, `source/` |
| [Drops](https://github.com/magemonkeystudio/divinity/wiki/Drops) | mob drop tables | `mobs/`, `tables/` |
| [Essences](https://github.com/magemonkeystudio/divinity/wiki/Essences) | essence socketing | `items/`, `merchant.yml` |
| [Extractor](https://github.com/magemonkeystudio/divinity/wiki/Extractor) | remove sockets | `items/` |
| [Fortify](https://github.com/magemonkeystudio/divinity/wiki/Fortify) | fortification stones | `items/` |
| [Gems](https://github.com/magemonkeystudio/divinity/wiki/Gems) | gem socketing | `items/`, `merchant.yml` |
| [Identify](https://github.com/magemonkeystudio/divinity/wiki/Identify) | reveal generated item stats | `items/`, `tomes/` |
| [Item Generator](https://github.com/magemonkeystudio/divinity/wiki/Item-Generator) | procedural items | `items/` |
| [Item Hints](https://github.com/magemonkeystudio/divinity/wiki/Item-Hints) | hints and glow | settings only |
| [Loot](https://github.com/magemonkeystudio/divinity/wiki/Loot) | loot containers | settings only |
| [Magic Dust](https://github.com/magemonkeystudio/divinity/wiki/Magic-Dust) | improve socket rates | `items/` |
| [Money](https://github.com/magemonkeystudio/divinity/wiki/Money) | money items | `items/` |
| [Party](https://github.com/magemonkeystudio/divinity/wiki/Party) | party play | settings only |
| [Sell](https://github.com/magemonkeystudio/divinity/wiki/Sell) | sell GUI | settings only |
| [Refine](https://github.com/magemonkeystudio/divinity/wiki/Refine) | refine item stats | `items/` |
| [Repair](https://github.com/magemonkeystudio/divinity/wiki/Repair) | repair durability | `items/` |
| [Runes](https://github.com/magemonkeystudio/divinity/wiki/Runes) | rune socketing | `items/`, `merchant.yml` |
| [Sets](https://github.com/magemonkeystudio/divinity/wiki/Sets) | set bonuses | `items/` |
| [Soulbound](https://github.com/magemonkeystudio/divinity/wiki/Soulbound) | binding and trading | settings only |

## Administrator rollout

- Enable and configure one module at a time on staging.
- Back up the plugin data folder and representative player inventories before changing item IDs, drop tables, socket rules, or failure behavior.
- Verify dependencies and permission nodes from each module page.
- Use module reloads for isolated content changes; restart after engine, storage, compatibility, or module-loading changes.
- Test success, failure, full-inventory, disconnect, death, and restart behavior before production use.

The shared command and permission model is documented in [06 - Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
