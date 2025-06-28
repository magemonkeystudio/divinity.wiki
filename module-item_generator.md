# 🛠️ Item Generator Editor (In-Game GUI)

The Item Generator Editor allows you to create and edit custom items entirely in-game using a powerful, visual interface. This guide explains each editor option and shows you how to use it to its full potential.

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
The editor GUI has **23 top-level options**, each mapped to a menu slot:

| Slot | Option               | Description                                                                 |
|------|----------------------|-----------------------------------------------------------------------------|
| 0    | Display Name         | Sets the item’s name shown to players (supports color codes).               |
| 1    | Material             | Selects allowed item materials and optionally assigns model data.           |
| 2    | Custom Model Data    | Sets a numeric value used with resource packs to change item appearance.    |
| 3    | Lore                 | Adds or edits item lore (multi-line tooltip text).                          |
| 4    | Amount               | Sets the item stack size (1–64).                                            |
| 5    | Level                | Defines the item’s minimum and maximum level.                               |
| 6    | Tier                 | Assigns a tier from your configuration (e.g., Common, Rare).                |
| 7    | Rarity               | Assigns a rarity level, useful for drop generation or loot tables.          |
| 8    | Item Type            | Categorizes the item (e.g., weapon, armor) for filtering or bonuses.        |
| 9    | Stats                | Adds custom stats like DAMAGE, DODGE_RATE, etc.                             |
| 10   | Abilities            | Adds triggered abilities (e.g., on-hit effects) and configures conditions.  |
| 11   | Requirements         | Adds usage requirements like level, class, tags, etc.                       |
| 12   | Item Flags           | Hides specific item properties (e.g., enchantments) using item flags.       |
| 13   | Enchantments         | Adds vanilla Minecraft enchantments and their levels.                      |
| 14   | Attribute Modifiers  | Sets attributes (e.g., attack speed, armor) with slot and operation rules.  |
| 15   | Potion Effects       | Applies potion effects when the item is held or worn.                      |
| 16   | Unbreakable          | Makes the item unbreakable (true/false toggle).                             |
| 17   | Durability           | Sets the max durability value or override.                                 |
| 18   | Socket Groups        | Adds socket types like GEM, ESSENCE, or RUNE to the item.                   |
| 19   | Prefixes             | Adds prefix templates to be used during item generation.                    |
| 20   | Suffixes             | Adds suffix templates to be used during item generation.                    |
| 21   | Tags                 | Adds internal tags used for filtering, drops, or logic rules.               |
| 22   | Save / Confirm       | Finalizes and saves your changes to the item definition.                    |

Each option has its own dedicated page:

```
## Editor Option Docs
- [[Editor: Display Name|editor-display-name]]
- [[Editor: Material|editor-material]]
- [[Editor: Custom Model Data|editor-model-data]]
- [[Editor: Lore|editor-lore]]
- [[Editor: Amount|editor-amount]]
- [[Editor: Level|editor-level]]
- [[Editor: Tier|editor-tier]]
- [[Editor: Rarity|editor-rarity]]
- [[Editor: Item Type|editor-item-type]]
- [[Editor: Stats|editor-stats]]
- [[Editor: Abilities|editor-abilities]]
- [[Editor: Requirements|editor-requirements]]
- [[Editor: Item Flags|editor-item-flags]]
- [[Editor: Enchantments|editor-enchantments]]
- [[Editor: Attribute Modifiers|editor-attributes]]
- [[Editor: Potion Effects|editor-potions]]
- [[Editor: Unbreakable|editor-unbreakable]]
- [[Editor: Durability|editor-durability]]
- [[Editor: Socket Groups|editor-sockets]]
- [[Editor: Prefixes|editor-prefixes]]
- [[Editor: Suffixes|editor-suffixes]]
- [[Editor: Tags|editor-tags]]
```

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
