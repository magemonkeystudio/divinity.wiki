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

Create a new generator:
```
/itemgenerator create <id>
```

Open the editor for an existing generator:
```
/itemgenerator edit <id>
```

- Saves changes instantly without needing to reload files.
- Accessible only with the appropriate permission node.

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

## 💡 Tips

- Use **prefix/suffix templates** for randomized affix combinations.
- **Whitelist or blacklist materials** for each template using the `Materials` editor section.
- Use **stat scaling** to make a single generator relevant across many levels.
- Structure your generator templates by tier, theme, or gear type for maximum flexibility.

---

## 🧪 Available Commands

```
/itemgenerator help
```
Shows the help page with available subcommands.

```
/itemgenerator get <id> [level] [amount]
```
Get a generated item by ID.

```
/itemgenerator give <player> <id> [level] [amount]
```
Give a generated item to a player.

```
/itemgenerator drop <world> <x> <y> <z> <id> [level] [amount]
```
Drops the generated item at specific world coordinates.

```
/itemgenerator list [page]
```
Lists all item generator IDs.

```
/itemgenerator reload
```
Reloads the item generator module.

```
/itemgenerator create <id>
```
Creates a new item generator.

```
/itemgenerator edit <id>
```
Opens the in-game editor for an existing generator.

---

Return to: [[Home|home]]
