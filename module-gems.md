# 💎 Gems

Gems are socketable items that grant passive stats, abilities, or special effects when inserted into gear. This page explains how to define custom gems and configure them for your server.

---

## 📁 File Location

Gem definitions are stored in:

```
plugins/Divinity/modules/gems/items/
```

Each `.yml` file defines a single gem.

---

## 🧾 Gem Structure Overview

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

### 🔍 Key Fields

| Field | Description |
|-------|-------------|
| `material` | Minecraft item type |
| `name` | Display name |
| `lore` | Tooltip description |
| `socket-display` | Text shown in the socket list |
| `tier` | Item tier |
| `level` | Min and max gem levels |
| `uses-by-level` | Uses per gem level |
| `success-rate-by-level` | Success chance for socketing |

---

## 🧠 Bonuses & Stats

To add stats or bonuses when socketed, use `bonuses-by-level`:

```yaml
bonuses-by-level:
  '1':
    item-stats:
      DODGE_RATE: 2.0
    damage-types: { }
    defense-types: { }
```

This supports level scaling and stat customization.

---

## 🔮 Fabled Skills

Gems can activate **Fabled Skills** when socketed. Skills may be passive or trigger-based:

```yaml
fabled-skills:
  default:
    skills:
      - agility_dash
    passive: true
    trigger-type: NONE
```

| Field | Description |
|-------|-------------|
| `skills` | List of skill IDs from your Fabled skill definitions |
| `passive` | If true, the skill is always active |
| `trigger-type` | One of the following: `NONE`, `ON_HIT`, `ON_KILL`, `ON_DAMAGE`, `ON_HEAL`, `ON_DEATH`, `ON_CRIT`, `ON_CAST` |

---

## 📘 Example: Nugget of Agility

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
    damage-types: { }
    defense-types: { }
  '2':
    item-stats:
      DODGE_RATE: 2.5
    damage-types: { }
    defense-types: { }
  '3':
    item-stats:
      DODGE_RATE: 3.0
    damage-types: { }
    defense-types: { }

fabled-skills:
  default:
    skills:
      - agility_dash
    passive: true
    trigger-type: NONE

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

## 🧪 How to Add a New Gem

1. Create a new file in `plugins/Divinity/modules/gems/items/`
2. Fill in your gem configuration using the structure above
3. Reload the plugin or restart your server
4. Test the gem on gear with compatible sockets

---

## 📚 Related Pages

- [[module-fortify]]
- [[module-extractor]]
- [[essence-settings]]
