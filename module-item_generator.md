# 🎲 Item Generator Module

The **Item Generator** module enables procedural item creation using flexible templates. Rather than defining individual items, you create rules, filters, and probabilities that allow the system to generate thousands of possible item variants dynamically.

This is ideal for:
- Loot tables  
- Dungeon rewards  
- Mob drops  
- Progression-based item scaling  
- Randomized crafting systems

---

## 🎮 In-Game Editor

Divinity provides a full-featured in-game GUI for editing item generator templates.

- `/itemgenerator create <id>` — Creates a new generator with the given ID.
- `/itemgenerator edit <id>` — Opens the in-game editor for an existing generator.

Changes are saved instantly and do not require manual reloading.

---

## 🧱 Top-Level Editor Options

Each item generator has the following editable properties:

- [[Editor: Name Format|editor-name-format]]
- [[Editor: Materials|editor-materials]]
- [[Editor: Lore Format|editor-lore-format]]
- [[Editor: Custom Model Data|editor-model-data]]
- [[Editor: Color|editor-color]]
- [[Editor: Durability|editor-durability]]
- [[Editor: Unbreakable|editor-unbreakable]]
- [[Editor: Prefix Chance|editor-prefix-chance]]
- [[Editor: Suffix Chance|editor-suffix-chance]]
- [[Editor: Armor Trimmings|editor-armor-trimmings]]
- [[Editor: Item Flags|editor-item-flags]]
- [[Editor: Enchanted|editor-enchanted]]
- [[Editor: Skull Hash|editor-skull-hash]]
- [[Editor: Stat Bonuses|editor-stat-bonuses]]
- [[Editor: Minimum Level|editor-minimum-level]]
- [[Editor: Maximum Level|editor-maximum-level]]
- [[Editor: Tier|editor-tier]]
- [[Editor: Ammo Types|editor-ammo-types]]
- [[Editor: Hand Types|editor-hand-types]]
- [[Editor: Damage Types|editor-damage-types]]
- [[Editor: Defense Types|editor-defense-types]]
- [[Editor: Item Stats|editor-item-stats]]
- [[Editor: Fabled Attributes|editor-fabled-attributes]]
- [[Editor: Sockets|editor-sockets]]
- [[Editor: Requirements|editor-requirements]]
- [[Editor: Enchantments|editor-enchantments]]
- [[Editor: Skills|editor-skills]]
- [[Editor: Uses by Level|editor-uses-by-level]]

---

## 🧪 Available Commands

- `/itemgenerator help` — Show help page.
- `/itemgenerator create <id>` — Create a new generator.
- `/itemgenerator edit <id>` — Open the in-game editor.
- `/itemgenerator get <id> [level] [amount]` — Get a generated item.
- `/itemgenerator give <player> <id> [level] [amount]` — Give an item to a player.
- `/itemgenerator drop <world> <x> <y> <z> <id> [level] [amount]` — Drop an item in the world.
- `/itemgenerator list [page]` — List all generator IDs.
- `/itemgenerator reload` — Reload the module.

---

## 🔐 Permissions

| Permission Node                          | Description                               |
|------------------------------------------|-------------------------------------------|
| `divinity.itemgenerator.edit`            | Allows use of `/itemgenerator edit`       |
| `divinity.itemgenerator.create`          | Allows use of `/itemgenerator create`     |
| `divinity.itemgenerator.get`             | Allows use of `/itemgenerator get`        |
| `divinity.itemgenerator.give`            | Allows use of `/itemgenerator give`       |
| `divinity.itemgenerator.drop`            | Allows use of `/itemgenerator drop`       |
| `divinity.itemgenerator.list`            | Allows use of `/itemgenerator list`       |
| `divinity.itemgenerator.reload`          | Allows use of `/itemgenerator reload`     |
| `divinity.itemgenerator.preview`         | Allows use of `/itemgenerator preview`    |

---

Return to: [[Home|home]]
