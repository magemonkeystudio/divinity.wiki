# ✴️ Essences Module

The **Essences** module defines magical essences — special items that apply effects, enhancements, or visual traits when socketed into gear. Each essence is configured individually and can display particle effects, have socketing restrictions, and support success chance mechanics.

---

## 📁 File Locations

Essences are stored in:

```
plugins/Divinity/modules/essences/
```

- `items/` — Contains individual essence files (e.g. `embers.yml`)
- `merchant.yml` — Configures the merchant socketing GUI (see [[essence-merchant]])
- `settings.yml` — Global settings and GUI behavior (see [[essence-settings]])

Each file in `items/` represents a separate essence item.

---

## 🧱 Defining Essences

You must manually create each essence file inside the `items/` folder. Here's a basic file structure:

```
plugins/Divinity/modules/essences/items/example.yml
```

---

## 🧪 Full Example with Field Breakdown

```yaml
material: GLOWSTONE_DUST                      # Vanilla Minecraft material
name: Essence of Trail                        # Display name
lore:                                         # Tooltip shown when hovering
  - '&7Creates a &fLight Trail %ITEM_LEVEL_ROMAN% &7behind you.'
socket-display: '&eLight Trail %ITEM_LEVEL_ROMAN%'  # Display name when socketed
enchanted: true                               # Adds glow effect
item-flags:                                   # Hides attributes and enchantments
  - '*'
tier: common                                  # Rarity tier

level:                                        # Level range of the essence
  min: 1
  max: 1

uses-by-level:                                # Number of socketing uses per level
  '1': 1

success-rate-by-level:                        # Socketing success rate
  '1': '75'                                   # 75% flat
  '2': 30 * %ITEM_LEVEL%                      # Dynamic by item level
  '3': '30:50'                                # Range: 30–50%

effect:                                       # Particle effect when socketed
  type: FOOT                                  # Where to render effect (see below)
  name: REDSTONE:225,225,125                  # Particle type with optional RGB
  speed: 0.2                                  # Particle velocity
  amount: 15                                  # Number of particles
  offset-x: 0.25                              # Spread in X direction
  offset-y: 0.1                               # Spread in Y direction
  offset-z: 0.25                              # Spread in Z direction

target-requirements:                          # Restrict what items this can apply to
  type:
    - ARMOR                                   # Must be armor
  level:
    '1': 10                                   # Item must be at least level 10
  module:
    - '*'                                     # Works on any module
  socket: default                             # Must use default socket type
```

---

## ✨ Particle Effects

The `effect` section controls visual effects emitted by a socketed item.

### Valid `type` Values

These correspond to internal effect locations:

- `SELF` — Effects spawn around the player
- `FOOT` — Effects trail at the player's feet
- `HEAD` — Effects appear above the player's head

These are defined by the plugin’s internal `EssenceEffectTargetType`.

### Example

```yaml
effect:
  type: FOOT
  name: FLAME
  speed: 0.1
  amount: 10
  offset-x: 0.2
  offset-y: 0
  offset-z: 0.2
```

---

## 🧪 Socketing Mechanics

Essences can include socketing success rates and usage limits:

```yaml
success-rate-by-level:
  '1': '75'               # Flat chance
  '2': 30 * %ITEM_LEVEL%  # Formula-based chance
  '3': '30:50'            # Range-based chance

uses-by-level:
  '1': 3                  # Essence can be used 3 times at level 1
```

These are evaluated when players attempt to apply the essence to a target item.

---

## 🎯 Target Requirements

Essences can restrict which items they are valid for using the `target-requirements` section:

```yaml
target-requirements:
  type:
    - ARMOR
  level:
    '1': 5
  module:
    - custom_items
  socket: default
```

Essences can limit their usage by:
- Item type (ARMOR, WEAPON, etc.)
- Minimum item level
- Required module
- Socket group name

---

## 🧱 Example Visual Effect Essences

These examples demonstrate particle effects using the `effect` field. You can view their configs in these pages:

- [[essence-embers]] – Emits orange flame particles
- [[essence-frost]] – Trails icy particles
- [[essence-spores]] – Produces drifting green spores
- [[essence-sparks]] – Creates redstone spark bursts
- [[essence-shadows]] – Releases black smoke trails
- [[essence-bloom]] – Petal particles bloom around the player
- [[essence-radiance]] – Glows with yellow aura particles
- [[essence-storm]] – Crackles with static-like effects
- [[essence-void]] – Swirls with dark portal particles
- [[essence-ascension]] – Releases soul particles from below

Each page includes full YAML files to copy or customize.

---

## 📚 Related Pages

- [[module-essences]]
- [[essence-merchant]]
- [[essence-settings]]
- [[module-drops]]
- [[actions-system-hub]]
