# 🗡️ item_stats/damage.yml

This file defines all **damage types** recognized by Divinity. These types determine how damage is handled during combat, how it displays in item lore, and how it interacts with defense types and modifiers.

Damage types are assigned via the `DAMAGE` stat on items or abilities and can include lore formatting, conditional scaling, and Bukkit cause bindings.

---

## 🧾 Default Damage Types

```yaml
_vanilla_generic:
  priority: 50
  name: 'Generic'
  format: '&6⚔ %name%: &f%value% %condition%'
  attached-damage-causes:
    - DROWNING
    - STARVATION
    - SUFFOCATION
    - SUICIDE
    - THORNS
    - VOID
  on-hit-actions: { }
  biome-damage-modifier: { }
  entity-type-modifier: { }
  mythic-mob-faction-modifier: { }

physical:
  priority: 1000
  name: Physical Damage
  format: '&6⚔ %name%: &f%value% %condition%'
  attached-damage-causes: [ ]
  on-hit-actions: { }
  biome-damage-modifier:
    PLAINS: 1.0
  entity-type-modifier:
    PIG: 1.0
  mythic-mob-faction-modifier:
    faction: 1.0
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