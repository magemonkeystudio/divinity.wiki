# 📊 item_stats/stats.yml

This file defines all **item stats** recognized by Divinity. Stats can affect player combat, movement, survivability, and loot, and are applied automatically when items with these stats are equipped or held. Some stats are passive (e.g., max health), while others trigger conditionally (e.g., burn rate, bleed chance).

Each stat entry supports formatting, capacity limits, and optional effect-specific settings.

---

## 🧰 How Stats Work

- Stats are defined in this file and linked to attributes in the Divinity engine.
- Most stats apply automatically based on the equipped items’ values.
- Stats can appear in lore using the provided `format`.
- Some stats include additional behavior or formulas via a `settings` section.

Key attributes:

| Field      | Description |
|------------|-------------|
| `enabled`  | If false, the stat will be ignored entirely. |
| `name`     | Display name for this stat in lore. |
| `format`   | Controls how the stat appears in item lore. Use `%name%`, `%value%`, and `%condition%`. |
| `capacity` | The maximum value a player can reach for this stat. `-1` means unlimited. |
| `settings` | (Optional) Custom logic, such as damage formulas, regeneration rate, or status durations. |

---

## ⚔️ Offensive Stats

### **AOE_DAMAGE**
- **Description:** Increases damage dealt by skills or attacks that hit multiple targets (area-of-effect).
- **Behavior:** Applies a flat percentage boost to AoE-type skills or effects.
- **Capacity:** Unlimited (`-1`).

---

### **PVP_DAMAGE**
- **Description:** Bonus damage dealt specifically to other players.
- **Behavior:** Applies only during PvP combat scenarios. Calculated independently of base damage.
- **Capacity:** 200%

---

### **PVE_DAMAGE**
- **Description:** Bonus damage dealt to non-player entities (mobs, bosses, etc.).
- **Behavior:** Works exactly like PVP_DAMAGE but applies only to non-player targets.
- **Capacity:** 200%

---

### **CRITICAL_RATE**
- **Description:** Chance to trigger a critical strike, increasing total damage.
- **Behavior:** Rolled during every attack or skill. If successful, CRITICAL_DAMAGE is applied.
- **Capacity:** 100%

---

### **CRITICAL_DAMAGE**
- **Description:** Multiplier applied when a critical strike occurs.
- **Behavior:** Increases the damage output of crits. Stacks with other bonuses.
- **Capacity:** 3.5 (350%)

---

### **PENETRATION**
- **Description:** Ignores a portion of the target's armor or defense.
- **Behavior:** Reduces the effectiveness of damage mitigation when hitting an enemy.
- **Capacity:** 60%

---

### **VAMPIRISM**
- **Description:** Converts a portion of damage dealt into health.
- **Behavior:** Heals the attacker for a percentage of damage dealt.
- **Capacity:** 35%

---

### **BURN_RATE**
- **Description:** Chance to ignite the target, dealing damage over time.
- **Behavior:** Triggers a fire damage-over-time effect on hit.
- **Capacity:** 100%

---

---

### **BLEED_RATE**
- **Description:** Chance to apply a bleeding effect to the target.
- **Behavior:** Inflicts damage over time if the chance succeeds. The damage and duration are controlled by internal settings:
  - **Damage:** 50% of the original hit (can be customized).
  - **Duration:** 10 seconds.
  - **Scales with:** The original attack's damage (not max health).
- **Capacity:** 75%

```

- **Damage:** 50% of the original hit unless overridden.  
- **Duration:** 10 seconds.  
- **Capacity:** 75%

---

### **DISARM_RATE**
- **Description:** Chance to disarm the opponent, temporarily removing their weapon.
- **Behavior:** Rolls a chance to trigger on hit. Requires compatibility with target handling logic.
- **Capacity:** 25%

---

### **RANGE**
- **Description:** Increases the attack or skill range of a weapon or ability.
- **Behavior:** Affects how far attacks or abilities can target or hit.
- **Capacity:** 7.0 (blocks/meters)

---

### **THORNMAIL**
- **Description:** Reflects a portion of damage back to the attacker.
- **Behavior:** Passive effect that applies return damage on being hit.
- **Capacity:** 35%
