# 🛠️ Dismantle Module

The **Dismantle** module allows players to break down gear into materials using configurable tools. This supports recycling equipment and adding resource sinks in your RPG economy.

---

## 📦 How It Works

Players use a **Dismantle Tool** item to destroy another item and receive rewards. The tool defines:

- **What items can be dismantled** (target requirements)
- **How many uses it has**
- **What tiers/levels it supports**

The dismantled item must define what it gives via `dismantle-rewards`.

---

## 🔧 Tool Item Format

A dismantle item must include:

```yaml
material: SHEARS
name: Armor Dismantle Tool
lore: []
tier: common

item-flags:
  - '*'

uses-by-level:
  '1': 1   # 1 use at level 1
  '2': 2   # 2 uses at level 2
  '3': 3   # 3 uses at level 3

level:
  min: 1
  max: 3

target-requirements:
  type:
    - ARMOR           # Only dismantle armor items
  level:
    '1': 1            # Minimum target item level
  module:
    - '*'             # Accept items from any module
```

---

## 🎁 Defining Dismantle Rewards

In the item being dismantled, define:

```yaml
dismantle-rewards:
  - "IRON_INGOT:3"
  - "MAGIC_ESSENCE:1"
```

These rewards are given when the item is dismantled.

If this section is missing, the item cannot be dismantled.

---

## ⚙️ GUI Integration

You can configure GUI menus to trigger dismantling actions (if supported). Example:

```yaml
action-executors:
  - '[DISMANTLE] ~target: self;'
```

Or use `/divinity dismantle` to open a menu if your server defines one.

---

## 🔐 Permissions

```yaml
divinity.dismantle.use      # Allows using dismantle tools
divinity.dismantle.bypass   # Bypasses restrictions or requirements
```

---

## 🧪 Tips

- Combine with **Essences**, **Loot**, and **Crafting** for full item lifecycle.
- Use rarity or level restrictions to control reward economy.
- Add particle or sound effects using the [Actions System](actions-system-hub) for feedback.
