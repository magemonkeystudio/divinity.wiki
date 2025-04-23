# Arrows Module

The Arrows module in Divinity allows you to create custom projectile items (arrows or similar) with special effects and stats that activate on flight or on hit. These items are managed through `.yml` files and can be triggered by players using bows or other ranged weapons.

---

## 📁 File Structure

Arrows module files are located in:

```
modules/arrows/
├── items/
│   ├── arrow_flame.yml
│   ├── arrow_pierce.yml
│   └── snowball_explosive.yml
├── settings.yml
```

---

## ⚙️ Configuration File: `settings.yml`

```yaml
command-aliases: arrows

settings:
  allow-infinity-enchant: false  # Whether Infinity enchantment prevents arrow consumption

item-format:
  name: '%TIER_COLOR%%ITEM_NAME% %ITEM_LEVEL_ROMAN%'
  lore:
    - '%ITEM_LORE%'
```

---

## 🧪 Custom Arrow Items

Each arrow is defined in `items/` and supports the following sections:

### Required Fields
```yaml
material: ARROW | SNOWBALL | etc
name: 'Flame Arrow'
tier: common
level:
  min: 1
  max: 1
```

### Bonuses by Level
```yaml
bonuses-by-level:
  '1':
    additional-stats:
      BURN_RATE: 100.0
    additional-damage:
      fire: 10.0%
    defense-ignoring:
      fire: 3.0%
```

### Fly and Hit Actions

You can use the Codex action system to trigger effects:

#### `on-fly-actions`
Triggered while the projectile is flying.
```yaml
on-fly-actions:
  default:
    target-selectors:
      self:
        - '[SELF]'
    action-executors:
      - '[PARTICLE_SIMPLE] ~name: FLAME; ~amount: 1; ~offset:0,0,0; ~speed: 0; ~target: self;'
```

#### `on-hit-actions`
Triggered when the projectile hits.
```yaml
on-hit-actions:
  default:
    target-selectors:
      sight:
        - '[FROM_SIGHT] ~distance: 3; ~party-member: false; ~attackable: true; ~allow-self: false;'
    action-executors:
      - '[PARTICLE_SIMPLE] ~name: LAVA; ~offset:0.3,0.3,0.3; ~speed: 0.2; ~amount: 20; ~target: sight;'
```

---

## 💥 Built-in Examples

| File | Material | Description |
|------|----------|-------------|
| `arrow_flame.yml` | ARROW | Ignites enemies and deals fire damage |
| `arrow_pierce.yml` | ARROW | Ignores 50% defense but does less damage |
| `snowball_explosive.yml` | SNOWBALL | Explodes on hit, damaging nearby enemies |

---

## 🏹 Gameplay Behavior

- When a player fires a bow, the first matching custom arrow from their inventory is used.
- Arrows support leveling and stat scaling via the `bonuses-by-level` section.
- Actions can include particles, damage, sounds, and more using Codex action types.

---

## 🔁 Infinity Enchant Behavior

If `allow-infinity-enchant: false`, then players using Infinity bows will still consume arrows unless overridden.

---

## 🔄 Reloading

Reload with:
```
/divinity module reload arrows
```

---

## 🧩 Integration Notes

- Custom arrows are based on the `LeveledItem` system.
- Supported damage/defense types are the same as other modules (fire, physical, etc.).
- Actions support all Codex target selectors and effects.

