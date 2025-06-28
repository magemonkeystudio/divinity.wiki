# 💥 Arrows: Explosive Arrow

This arrow detonates on impact, dealing area damage and applying stat bonuses or penalties. Designed for burst AoE combat, it's ideal for high-risk, high-reward playstyles.

---

## 📄 Full Example Configuration

```yaml
material: ARROW
name: Explosive Arrow
lore:
- '&f⚔ &7Dodge Rate: &c-10%'
- '&f⚔ &7Burn Rate: &a+15%'
- ''
- '&7This arrow will &fexplode &7on'
- '&7hit and damage all enemies in a'
- '&7range of &f5 blocks&7.'
tier: common
level:
  min: 1
  max: 1
bonuses-by-level:
  '1':
    additional-stats:
      BURN_RATE: 15.0
      DODGE_RATE: -10.0
    additional-damage:
      physical: 10%
    defense-ignoring: {}
on-fly-actions:
  default:
    conditions:
      list: []
      actions-on-fail: 'null'
    action-executors:
    - '[PARTICLE_SIMPLE] ~name: SMOKE_NORMAL; ~amount: 1; ~offset:0,0,0; ~speed: 0;
      ~target: self;'
    target-selectors:
    - '[SELF] ~name: self;'
on-hit-actions:
  default:
    conditions:
      list: []
      actions-on-fail: 'null'
    action-executors:
    - '[PARTICLE_SIMPLE] ~name: EXPLOSION_LARGE; ~offset:2,2,2; ~speed: 0.1; ~amount: 50; ~target: self;'
    - '[SOUND] ~name: ENTITY_GENERIC_EXPLODE; ~target: all;'
    - '[DAMAGE] ~amount: -50%; ~target: near;'
    target-selectors:
    - '[RADIUS] ~distance: 5; ~party-member: false; ~attackable: true; ~allow-self: false; ~name: near;'
    - '[RADIUS] ~distance: 5; ~allow-self: true; ~name: all;'
    - '[SELF] ~name: self;'
target-requirements: {}
```

---

## 🧠 Explanation of Fields

| Field                   | Description |
|-------------------------|-------------|
| `material`              | The base item type for the projectile (e.g., `ARROW`) |
| `name`                  | The item name shown to players |
| `lore`                  | Tooltip description and stat indicators. Includes burn and dodge modifiers and a textual summary of the effect |
| `tier`                  | A custom tag used for categorization, e.g., `common`, defined in `config.yml` |
| `level`                 | Defines the minimum and maximum item level. Used in scaling calculations |
| `bonuses-by-level`      | Stats that apply at specific item levels. Includes: |
| — `additional-stats`    | Stat boosts/penalties (e.g., +15% burn, -10% dodge) |
| — `additional-damage`   | Flat or % damage bonuses added to existing values |
| — `defense-ignoring`    | Reserved for ignoring certain defenses (unused here) |
| `on-fly-actions`        | Actions that occur while the arrow is in flight. In this case, smoke particles are shown |
| `on-hit-actions`        | The core behavior on impact: |
| — `PARTICLE_SIMPLE`     | Shows a large explosion particle on hit |
| — `SOUND`               | Plays an explosion sound |
| — `DAMAGE`              | Deals 50% of normal damage to all valid nearby entities |
| — `target-selectors`    | Specifies targets for effects (5 block radius, enemies only) |
| `target-requirements`   | Optional condition filters (empty in this case) |

---

## 💡 Usage Notes

- The explosion damage is **percentage-based** (`-50%`), allowing it to scale with the bow or item launching the arrow.
- `DODGE_RATE` and `BURN_RATE` affect how the user interacts with mechanics relying on those stats.
- Damage is AoE and affects all enemies within a 5 block radius.
- Good for aggressive, burst-heavy builds or bosses.

---

Return to: [[Arrows Module|module-arrows]]
