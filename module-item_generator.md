# 🛠️ Item Generator Editor (In-Game GUI)

The Item Generator Editor allows you to create and edit custom items entirely in-game using a powerful, visual interface.

While you *can* use it to create a single item with fixed properties, its real strength lies in defining **item templates** with rules, filters, and weighted possibilities. These templates can be used to generate hundreds of unique item variations on the fly—perfect for loot tables, dungeon rewards, mob drops, and scalable progression systems.

With support for stat ranges, prefix/suffix systems, material whitelists, socket groups, and conditional generation, the Item Generator makes procedural item design both easy and deeply configurable.

---

## 🎮 Accessing the Editor
To open the editor:
```
/itemgen edit <id>
```
- If the item ID exists, it will be loaded.
- If it doesn’t, a new entry will be created.

---

## 🗂️ Editor Options

- [[Editor: Display Name|editor-display-name]] – Sets the item’s name shown to players (supports color codes).
- [[Editor: Material|editor-material]] – Selects allowed item materials and optionally assigns model data. Supports whitelist/blacklist logic.
- [[Editor: Custom Model Data|editor-model-data]] – Sets a numeric value used with resource packs to change item appearance.
- [[Editor: Lore|editor-lore]] – Adds or edits item lore (multi-line tooltip text).
- [[Editor: Amount|editor-amount]] – Sets the item stack size (1–64).
- [[Editor: Level|editor-level]] – Defines the item’s minimum and maximum level.
- [[Editor: Tier|editor-tier]] – Assigns a tier from your configuration (e.g., Common, Rare).
- [[Editor: Rarity|editor-rarity]] – Assigns a rarity level, useful for drop generation or loot tables.
- [[Editor: Item Type|editor-item-type]] – Categorizes the item (e.g., weapon, armor) for filtering or bonuses.
- [[Editor: Stats|editor-stats]] – Adds custom stats like DAMAGE, DODGE_RATE, etc.
- [[Editor: Abilities|editor-abilities]] – Adds triggered abilities (e.g., on-hit effects) and configures conditions.
- [[Editor: Requirements|editor-requirements]] – Adds usage requirements like level, class, tags, etc.
- [[Editor: Item Flags|editor-item-flags]] – Hides specific item properties (e.g., enchantments) using item flags.
- [[Editor: Enchantments|editor-enchantments]] – Adds vanilla Minecraft enchantments and their levels.
- [[Editor: Attribute Modifiers|editor-attributes]] – Sets attributes (e.g., attack speed, armor) with slot and operation rules.
- [[Editor: Potion Effects|editor-potions]] – Applies potion effects when the item is held or worn.
- [[Editor: Unbreakable|editor-unbreakable]] – Makes the item unbreakable (true/false toggle).
- [[Editor: Durability|editor-durability]] – Sets the max durability value or override.
- [[Editor: Socket Groups|editor-sockets]] – Adds socket types like GEM, ESSENCE, or RUNE to the item.
- [[Editor: Prefixes|editor-prefixes]] – Adds prefix templates to be used during item generation.
- [[Editor: Suffixes|editor-suffixes]] – Adds suffix templates to be used during item generation.
- [[Editor: Tags|editor-tags]] – Adds internal tags used for filtering, drops, or logic rules.
- [[Editor: Save / Confirm|editor-save]] – Finalizes and saves your changes to the item definition.

---

## 🚀 Quickstart Tasks (Common Use Cases)

These guides walk you through real examples using the editor.

### 🔹 Create a Basic Weapon
1. `/itemgen edit iron_sword_01`
2. Set **Material** to `IRON_SWORD`
3. Set **Display Name** to `&fIron Shortsword`
4. Set **Stats** → Add `DAMAGE: 10.0`
5. Set **Tier** to `common`
6. Click **Save**

### 🔹 Create a Randomized Loot Item
1. `/itemgen edit rare_boots_01`
2. Set **Material** whitelist:
   - LEATHER_BOOTS
   - IRON_BOOTS
   - DIAMOND_BOOTS
3. Add multiple **Model Data** per material:
   - 1, 2, 3 (for LEATHER_BOOTS)
4. Set **Prefixes** with random weights
5. Save

### 🔹 Prevent Certain Item Types from Generating
1. In **Item Type**, whitelist only `armor`
2. Or set **Material Whitelist Reversed = true** to blacklist instead

### 🔹 Add Socketed Gems
1. Go to **Socket Groups**
2. Add `gem` type, 3 slots
3. Save and close

---

## 📌 Tips
- You don’t need to edit YAML files manually anymore—use this GUI!
- Pressing Shift while clicking may expose more options in submenus.
- Model Data can be randomized by providing multiple values under a material.

---

For full control and maximum performance, use the in-game editor as your primary method of item creation.

Return to: [[Item Generator Module|module-item_generator]]
