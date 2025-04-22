# 🗡️ item_stats/damage.yml

This file defines all **damage types** recognized by Divinity. These types determine how damage is handled during combat, how it displays in item lore, and how it interacts with defense types and modifiers.

Damage types are assigned via the `DAMAGE` stat on items or abilities and can include lore formatting, conditional scaling, and Bukkit cause bindings.

---

## 🧾 Default Damage Types

```yaml
physical:
  priority: 100
  name: Physical Defense
  format: '&6â–¸ %name%: &f%value% %condition%'
  block-damage-types:
    - physical
  protection-factor: 0.8

magical:
  priority: 10
  name: Magical Defense
  format: '&dâ–¸ %name%: &f%value% %condition%'
  block-damage-types:
    - magical
  protection-factor: 0.8

fire:
  priority: 10
  name: Fire Defense
  format: '&câ–¸ %name%: &f%value% %condition%'
  block-damage-types:
    - fire
  protection-factor: 0.8

poison:
  priority: 10
  name: Poison Defense
  format: '&aâ–¸ %name%: &f%value% %condition%'
  block-damage-types:
    - poison
  protection-factor: 0.8

water:
  priority: 10
  name: Water Defense
  format: '&9â–¸ %name%: &f%value% %condition%'
  block-damage-types:
    - water
  protection-factor: 0.8

wind:
  priority: 10
  name: Wind Defense
  format: '&7â–¸ %name%: &f%value% %condition%'
  block-damage-types:
    - wind
  protection-factor: 0.8
```

---

## ⚙️ Special Damage Types Explained

### 🔸 `_vanilla_generic`

This type is used to **catch and categorize specific vanilla Minecraft damage sources** that are not caused by items, such as:

- DROWNING  
- STARVATION  
- SUFFOCATION  
- SUICIDE  
- THORNS  
- VOID  

Divinity automatically assigns `_vanilla_generic` only when these exact `DamageCause` values are triggered, as defined in its `attached-damage-causes`.

> This damage type acts as a **bridge between a limited set of Bukkit `DamageCause`s and Divinity’s custom system**. It ensures non-item-based damage like environmental effects or self-harm can still be tracked, displayed, and modified through Divinity.

---

### 🔹 `physical`

The `physical` damage type is Divinity’s **default fallback** when no other custom damage type is explicitly assigned. It is used by:

- Melee attacks  
- Basic item hits  
- Projectiles without a custom damage type  

> Despite its name, `physical` is **not tied to vanilla Minecraft** in any way. It is a **custom internal type** used to replace or override Bukkit’s native damage logic when Divinity handles damage scaling or combat events.

It has:
- No `attached-damage-causes` (meaning it doesn’t auto-map to any Bukkit `DamageCause`)
- The highest `priority` by default, so it's always chosen unless another type is specified

You can safely replace `physical` with your own custom types if you prefer, but it will remain the fallback unless explicitly overridden.

---

## 📌 Key Settings

| Setting                   | Description |
|---------------------------|-------------|
| `priority`                | Controls which damage type takes effect when multiple types are applicable. The one with the highest priority is chosen and all others are ignored. |
| `attached-damage-causes` | Maps Bukkit `DamageCause`s (e.g., FIRE, LAVA) to this damage type. |
| `on-hit-actions`          | Triggers actions when this damage type is dealt. |
| `biome-damage-modifier`   | Multiplier for this damage based on biome. |
| `entity-type-modifier`    | Multiplier for this damage based on target entity. |
| `mythic-mob-faction-modifier` | Multiplier based on MythicMob faction of the target. |

---

## ➕ Example Custom Damage Type
> - `physical` is the **default fallback** used whenever damage is applied that does **not come from a defined Divinity damage type**. If no custom type is specified by the item, skill, or effect, Divinity will treat it as `physical` damage.  

```yaml
shadow:
  priority: 200
  name: Shadow Damage
  format: '&8☠ %name%: &f%value%'
  attached-damage-causes: []
  on-hit-actions: {}
  biome-damage-modifier: {}
  entity-type-modifier: {}
  mythic-mob-faction-modifier: {}
```

---

## 💬 Notes

- `%name%`, `%value%`, and `%condition%` are replaced dynamically when rendering lore.
- Damage types must match the `block-damage-types` defined in `defense.yml` to be reduced.
- Custom types can fully replace the use of `physical`, as long as you assign them explicitly.