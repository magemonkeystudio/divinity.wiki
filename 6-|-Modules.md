# Modules

Modules are optional gameplay features. Keep this page as the directory and use the child pages for the short operational notes.

## What this page is for

Use this page to identify the module that owns a behavior. Each child page separates the module's behavior settings from its content files, which prevents editing a global or unrelated configuration by mistake.

## Configuration file pattern

- `modules/<module>/settings.yml` — enables and tunes that module's behavior.
- `modules/<module>/items/` — module item definitions.
- `modules/<module>/tables/`, `mobs/`, `classes/`, `tomes/`, or `merchant.yml` — optional content sources used by specific modules.

| Module | Purpose |
|---|---|
| [Arrows](modules/arrows.md) | Custom arrow and ammunition items. |
| [Classes](modules/classes.md) | Classes, levels, skills, aspects, and class selection. |
| [Combat Log](modules/combat_log.md) | Combat messages, indicators, and damage logging. |
| [Consumables](modules/consumables.md) | Food, potions, and other consumable module items. |
| [Custom Items](modules/custom_items.md) | Static custom item definitions. |
| [Dismantle](modules/dismantle.md) | Break items down into configured results. |
| [Drops](modules/drops.md) | Mob and entity drop tables. |
| [Essences](modules/essences.md) | Essence socketing and essence merchants. |
| [Extractor](modules/extractor.md) | Extract sockets or components from items. |
| [Fortify](modules/fortify.md) | Apply or remove fortification stones. |
| [Gems](modules/gems.md) | Gem socketing and gem merchants. |
| [Identify](modules/identify.md) | Identify items and reveal hidden stats. |
| [Item Generator](modules/item_generator.md) | Procedural item and loot generation. |
| [Item Hints](modules/item_hints.md) | Item hints and visual glow. |
| [Loot](modules/loot.md) | Loot containers and loot-box behavior. |
| [Magic Dust](modules/magic_dust.md) | Dust-based item actions and materials. |
| [Money](modules/money.md) | Divinity money items/economy integration. |
| [Party](modules/party.md) | Parties, party chat, drops, and teleporting. |
| [Refine](modules/refine.md) | Increase item refinement level with success/failure rules. |
| [Repair](modules/repair.md) | Repair items through configured types or anvil behavior. |
| [Runes](modules/runes.md) | Rune socketing and rune merchants. |
| [Sell](modules/sell.md) | Sell items through the selling GUI. |
| [Sets](modules/sets.md) | Bonuses for wearing item sets. |
| [Soulbound](modules/soulbound.md) | Bind items to players or make them untradeable. |

Every module keeps its settings in `plugins/Divinity/modules/<module>/settings.yml`. Content such as items, tables, classes, and merchants is stored beside that file when the module supports it.
