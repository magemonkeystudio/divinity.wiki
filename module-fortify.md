# 🛡 Fortify Module

The **Fortify** module lets players strengthen gear by applying Fortify items to increase attributes like item level or stats. Server owners can configure which items can be fortified, how fortify items behave, and how many uses are available.

---

## 📁 File Locations

```
plugins/Divinity/modules/fortify/
```

- `items/` — Defines Fortify tools (used to apply upgrades)
- `settings.yml` *(not found in code)* — Not currently used

---

## 🔧 Fortify Items

Each Fortify item is defined in:

```
plugins/Divinity/modules/fortify/items/
```

These items allow strengthening of specific gear. They support level scaling and filtering using requirements.

---

## 🧪 Example

```yaml
material: NETHERITE_UPGRADE_SMITHING_TEMPLATE
name: '&dFortify Core'
tier: epic
enchanted: true
item-flags:
  - '*'

level:
  min: 1
  max: 2

uses-by-level:
  '1': 1
  '2': 2

target-requirements:
  type:
    - ARMOR
    - WEAPON
  level:
    '1': '1:10'
    '2': '11:20'
  module:
    - '*'
```

---

## 🎯 Valid `type` values

From `TargetItemType`:

- `ALL`
- `ARMOR`
- `WEAPON`
- `TOOL`
- `SHIELD`

---

## ⚙️ Behavior

- Players drag the Fortify item onto a compatible item.
- The plugin checks all `target-requirements`.
- If valid, the item is fortified (e.g., higher level).
- The fortify item loses a use.
- There is no GUI, success rate, or failure logic by default.

---

## 🪨 Example Fortify Stones

These pages provide working examples:

- [[fortify-stone_essence]] – Fortifies items socketed with essences  
- [[fortify-stone_gem]] – Fortifies items with gems  
- [[fortify-stone_refine]] – Fortifies refined gear  
- [[fortify-stone_rune]] – Fortifies items socketed with runes  

Each one represents a file placed under `modules/fortify/items/`.

---

## 📚 Related Pages

- [[module-extractor]]
- [[module-essences]]
- [[module-sockets]]
- [[actions-system-hub]]
