# ✴️ Essences Module

The **Essences** module defines magical essences — powerful items used for enchanting, upgrades, effects, or as ingredients in other systems. Each essence is defined in a YAML file that controls its appearance, level behavior, and compatibility with other features.

---

## 📁 File Structure

Essences are stored in:

```
plugins/Divinity/modules/essences/
```

This folder contains:

- `items/` – Individual essence definitions  
- `merchant.yml` – See [[essence-merchant]] for essence trading configuration  
- `settings.yml` – See [[essence-settings]] for global essence settings  

Each file plays a role in how essences are created, sold, and used.

---

## 📦 Defining Essences

Essence items are defined inside:

```
plugins/Divinity/modules/essences/items/
```

Each file in this folder represents one essence.

---

## 🧱 Example Effect Essences

These pages contain fully configured visual effect essences you can use as references:

- [[essence-embers]] – Emits orange flame particles
- [[essence-frost]] – Trails icy particles
- [[essence-spores]] – Produces green spore-like visuals
- [[essence-sparks]] – Releases redstone spark effects
- [[essence-shadows]] – Emits faint black smoke
- [[essence-bloom]] – Creates flower petal bursts
- [[essence-radiance]] – Radiates glowing yellow particles
- [[essence-storm]] – Drips electric-style particles
- [[essence-void]] – Swirls end-portal-like particles
- [[essence-ascension]] – Emits soul particles rising upward

---

## 🔧 Advanced Essence Example

```yaml
material: GLOWSTONE_DUST
name: Essence of Trail
lore:
  - '&7Creates a &fLight Trail %ITEM_LEVEL_ROMAN% &7behind you.'
socket-display: '&eLight Trail %ITEM_LEVEL_ROMAN%'
enchanted: true
item-flags:
  - '*'
tier: common

level:
  min: 1
  max: 1

uses-by-level:
  '1': 1

success-rate-by-level:
  '1': '75'

effect:
  type: FOOT
  name: REDSTONE:225,225,125
  speed: 0.2
  amount: 15
  offset-x: 0.25
  offset-y: 0.1
  offset-z: 0.25

target-requirements:
  type:
    - ARMOR
  level:
    '1': 10
  module:
    - '*'
  socket: default
```

---

## ⚙️ Usage

Essences can be used in:
- Visual trails and particle effects
- Equipment enhancement systems
- Dismantle rewards
- Mob drops (see [[module-drops]])

Other modules control how essences are consumed, unlocked, or socketed.

---

## 📚 Related Pages

- [[modules]]
- [[module-drops]]
- [[actions-system-hub]]
- [[essence-merchant]]
- [[essence-settings]]
