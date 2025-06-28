# 📈 Editor: Stat Bonuses

The **Stat Bonuses** editor option allows you to define flat bonuses that appear in item lore and are applied during generation. These bonuses can be based on the item's **material**, the user's **class**, or always active. All bonuses appear as **separate lines in the lore**, clearly displaying any additive effects.

---

## 🎛️ Bonus Types

When you open the editor, you'll find three sub-options:

---

### 1️⃣ Material Modifiers

Material Modifiers apply **directly to the rolled stat value**. The modifier is **added** to the result at the time of generation, and is **also displayed** as a separate bonus line in the item's lore.

#### 🔧 Can modify:
- Damage Types (e.g., `slashing`, `piercing`)
- Defense Types (e.g., `block`, `resist`)
- Item Stats (e.g., `strength`, `dexterity`)
- Fabled Attributes (if using the Fabled plugin)
- Ammo Stats
- Hand Stats

#### 💡 Example
```yaml
material-modifiers:
  IRON_SWORD:
    slashing: 2
```

If the generator rolls `Slashing: 3–4`, and the IRON_SWORD modifier is `+2`, the result becomes:
```
Slashing: 3–4
+2 Slashing
```

📌 This makes it easy to use a single file for a whole weapon group and let material determine relative power.

---

### 2️⃣ Material Bonuses

Material Bonuses do **not** affect the generated stat values — they simply add **an extra line in the lore**.

- Ideal for flavor or passive stat flavoring.
- Can be different from the main rolled stat.

#### 💡 Example
```yaml
material-bonuses:
  WOODEN_AXE:
    slashing: 1
```

Even if the item rolls:
```
Bludgeoning: 2–5
```
It can still show:
```
+1 Slashing
```

This allows you to indicate subtle differences between materials without adjusting the base output.

---

### 3️⃣ Class Bonuses

Class Bonuses apply **only if the player is the matching class**. However, the bonuses will **always appear in the lore**, regardless of the holder’s class.

- If the player meets the class requirement, the bonuses are applied.
- If not, they are shown in the lore but **have no effect**.

#### 💡 Example
```yaml
class-bonuses:
  Warrior:
    blunt: 2
    strength: 1
  Rogue:
    dexterity: 2
```

Item lore will always show:
```
[Class: Warrior] +2 Blunt, +1 Strength  
[Class: Rogue] +2 Dexterity
```

But the bonuses will only function if the player matches the class.

---

## ✅ Use Cases

- Use **Material Modifiers** to balance power across weapon types.
- Use **Material Bonuses** for lightweight visual flair or secondary traits.
- Use **Class Bonuses** to let shared gear behave differently for different players.
- Centralize logic into one generator file while still providing stat diversity.

---

Return to: [[Item Generator Module|module-item_generator]]
