# 💎 Gems

Gems are special items that can be socketed into equipment to grant powerful bonuses or unique abilities. This page explains how to create and configure gems using the Gems module in Divinity.

---

## 📁 File Location

Gem items are defined in:

```
plugins/Divinity/modules/gems/items/
```

Each `.yml` file represents one gem.

---

## 🧾 Basic Gem Example

```yaml
material: EMERALD
name: '&aGem of Vitality'
lore:
  - '&7Socket into gear to gain extra health.'
socket-display: '&a+10 Health'
enchanted: true
tier: rare

level:
  min: 1
  max: 1

uses-by-level:
  '1': 1

success-rate-by-level:
  '1': 100
```

---

## 🔍 Explanation of Key Fields

| Field                   | Description                                                                 |
|------------------------|-----------------------------------------------------------------------------|
| `material`             | Minecraft material for the gem item                                        |
| `name`                 | Display name of the gem                                                    |
| `lore`                 | Tooltip shown when hovering over the item                                  |
| `socket-display`       | What the item shows when socketed into gear                                |
| `enchanted`            | Whether the gem item glows                                                 |
| `tier`                 | Tier label for sorting/formatting                                          |
| `level`                | Minimum and maximum gem level                                              |
| `uses-by-level`        | How many times a gem can be used based on level                            |
| `success-rate-by-level`| Chance of successful socketing by level                                    |

---

## 💠 Bonuses and Stat Scaling

Gems can provide dynamic stat boosts based on their level:

```yaml
bonuses-by-level:
  '1':
    item-stats:
      DODGE_RATE: 2.0
  '2':
    item-stats:
      DODGE_RATE: 2.5
  '3':
    item-stats:
      DODGE_RATE: 3.0
```

---

## 🧬 Assigning Skills to Gems

To attach a skill to a gem, use the `skills` section. This defines the skill ID, its level, and how it appears in lore:

```yaml
skills:
  ability-1:
    level: 1
    lore-format:
      - '&bSample Ability: &7[&f%level%&7]'
```

You can add multiple skills using different keys (e.g. `ability-2`, `passive`, etc.).

---

## 📘 Full Example: Nugget of Agility

```yaml
material: GOLD_NUGGET
name: 'Nugget of Agility'
socket-display: '&aAgility Nugget %ITEM_LEVEL_ROMAN% &7(&fDodge +%ITEM_STAT_DODGE_RATE%%&7)'
lore:
  - '&7Dodge Rate: &f+%ITEM_STAT_DODGE_RATE%%'
tier: rare
enchanted: false
item-flags:
  - '*'

level:
  min: 1
  max: 3

uses-by-level:
  '1': 1

success-rate-by-level:
  '1': '40:80'
  '2': '35:70'
  '3': '30:60'

bonuses-by-level:
  '1':
    item-stats:
      DODGE_RATE: 2.0
  '2':
    item-stats:
      DODGE_RATE: 2.5
  '3':
    item-stats:
      DODGE_RATE: 3.0

skills:
  agility_dash:
    level: 1
    lore-format:
      - '&bAgility Dash: &7[&f%level%&7]'

target-requirements:
  level:
    '1': '1:10'
    '2': '10:20'
    '3': '30'
  type:
    - ARMOR
  socket: common
  module:
    - '*'
```

---

## ➕ Adding a New Gem

1. Create a new `.yml` file in `plugins/Divinity/modules/gems/items/`
2. Fill in the gem's material, name, stats, skills, etc.
3. Reload the plugin or restart your server
4. Test the gem by socketing it into compatible gear

---

## 📚 Related Pages

- [[module-fortify]]
- [[module-extractor]]
- [[essence-settings]]
