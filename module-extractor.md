# 🧰 Extractor Module

The **Extractor** module allows players to extract socketed items (like gems or runes) from gear. This gives flexibility for letting players reuse socketable components under specific conditions.

---

## 📁 File Locations

```
plugins/Divinity/modules/extractor/
```

- `items/` – Define extractor tools  
- `settings.yml` – Configure extraction behavior (see [[extractor-settings]])  

---

## 🔧 Extractor Tools

To create an extractor item, place a YAML file in:

```
plugins/Divinity/modules/extractor/items/
```

Each file defines a reusable tool with configurable level ranges, usage limits, and target filters.

---

## 🧪 Example: Armor Extraction Tool

```yaml
material: SHEARS
name: 'Armor Extraction Tool'
lore:
  - '&7Allows to extract item sockets.'
tier: common
item-flags:
  - '*'

level:
  min: 1
  max: 3

uses-by-level:
  '1': 1
  '2': 2
  '3': 3

target-requirements:
  type:
    - ARMOR
  level:
    '1': '1:5'
    '2': '6:15'
    '3': '16:30'
  module:
    - '*'
```

---

## 🔍 Field Breakdown

- `material`: Minecraft item used as the base tool (e.g., `SHEARS`)
- `name`, `lore`: Visual text shown to players
- `tier`: Optional tier classification
- `item-flags`: Visual modifiers (e.g., hide attributes or enchantments)

### 🔢 `level`

Defines the tool’s supported level range.

### ♻️ `uses-by-level`

Higher levels allow more uses. Each use consumes a charge.

### 🎯 `target-requirements`

Controls what items the extractor can be used on.

#### ✅ Valid `type` values:

- `ALL`
- `ARMOR`
- `WEAPON`
- `TOOL`
- `SHIELD`

You can combine multiple values:

```yaml
type:
  - ARMOR
  - TOOL
```

---

## ⚙️ Global Settings

If present, `settings.yml` controls extractor logic such as failure behavior or feedback.  
See: [[extractor-settings]]

---

## 🎮 Player Usage

1. Players obtain an extractor item.
2. Drag and drop it onto a socketed item in their inventory.
3. If the item matches all `target-requirements`, extraction succeeds.
4. The socketed item is removed and returned to the player.
5. The extractor loses a use.

---

## 📚 Related Pages

- [[module-essences]]
- [[essence-settings]]
- [[module-sockets]]
- [[extractor-settings]]
- [[actions-system-hub]]
