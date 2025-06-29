# ✴️ Essences Module

The **Essences** module defines magical essences — powerful items used for enchanting, upgrades, effects, or as ingredients in other systems. Each essence is defined in a YAML file that controls its appearance, level behavior, and compatibility with other features.

---

## 📁 File Location

Essences are defined in:

```
plugins/Divinity/modules/essences/
```

Each file corresponds to a single essence (e.g. `fire.yml`, `trail.yml`, `primal.yml`).

---

## 🧪 Basic Essence Format

```yaml
material: BLAZE_POWDER
name: '&cFire Essence'
tier: rare
lore:
  - '&7Used to enhance fire gear.'
glow: true
custom-model: 12
```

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

You can modify their color, speed, or offsets to match your desired visual theme.

---

## 🔧 Advanced Format Example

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

## 🎯 Target Requirements

Essences can limit what gear they attach to:

```yaml
target-requirements:
  type:
    - ARMOR
  module:
    - '*'
  socket: default
```

---

## ⚙️ Usage

Essences are commonly used in:
- **Socket systems**
- **Mob drops** (see [[module-drops]])
- **Dismantle results**
- **Visual upgrades**

---

## 📚 Related Pages

- [[modules]]
- [[module-drops]]
- [[actions-system-hub]]
