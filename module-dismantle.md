# ♻️ Dismantle Module

The **Dismantle** module allows players to break down items into materials or components using a GUI. This is useful for item recycling, crafting systems, and gear progression mechanics.

---

## 🧭 How It Works

Players can access the Dismantle interface via command or plugin GUI buttons. When an item is placed into the dismantle slot and confirmed, the item is removed and rewards are granted based on the item type and level.

Dismantling can:
- Return crafting materials.
- Drop upgrade materials or essences.
- Scale rewards based on item level or rarity.

---

## 🗂️ Files & Folders

Located at:
```
/plugins/Divinity/modules/dismantle/
```

| Name         | Description |
|--------------|-------------|
| `settings.yml` | Main configuration file for the dismantle module behavior. Controls GUI layout, rewards, animations, and costs. |
| `items/`       | Contains custom reward definitions for dismantling specific items or item types. |
| `source/`      | Used internally for source-to-result conversion logic (e.g. default dismantle behavior for item types). |

---

## ⚙️ settings.yml

This file controls how dismantling behaves globally.

```yaml
cost: 100
require-confirmation: true
title: '&8Dismantle Items'
slots:
  input: 22
  output: [11, 15]
rewards:
  default:
    - 'material:IRON_INGOT amount:1-3 chance:100'
    - 'material:GOLD_INGOT amount:1 chance:25'
```

| Field                 | Description |
|-----------------------|-------------|
| `cost`                | Economy cost to dismantle an item. |
| `require-confirmation`| If true, players must confirm before dismantling. |
| `title`               | GUI title. Supports color codes. |
| `slots.input`         | Slot index in GUI where item is placed. |
| `slots.output`        | Slots that display the dismantle rewards. |
| `rewards.default`     | Default rewards if no specific match is found. Format supports material, amount range, and chance. |

---

## 🧰 Custom Dismantle Files (`items/`)

You can define item-specific or group-based dismantle behavior by creating `.yml` files in the `items/` folder.

Examples:
- `sword.yml` – Defines dismantle output for all swords.
- `epic-tier.yml` – Applies to items of specific tiers.

---

## 🛠️ Source Files (`source/`)

The `source/` folder is used internally to process base dismantle rules per material, tier, or item category. This is optional for most users and typically auto-generated or edited by advanced setups.

---

## 🧪 Commands

```
/itemgenerator dismantle
/itemgenerator dismantle <true|false>
```

---

## 🔐 Permissions

| Node                                | Description                                  |
|-------------------------------------|----------------------------------------------|
| `divinity.itemgenerator.dismantle` | Allows access to the Dismantle system.       |
| `divinity.itemgenerator.admin`     | Grants all module editing capabilities.      |

---

Return to: [[Modules|Home]] • [[Item Generator|module-item_generator]] • [[Actions Hub|actions-hub]]
