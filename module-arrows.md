# 🏹 Arrows Module

The **Arrows Module** allows you to define custom projectile items like arrows or snowballs with dynamic behaviors, particle effects, skills, sounds, and conditional logic. These items are often used with bows or other launch mechanisms and can behave differently on flight or impact.

---

## 📁 Structure

The Arrows module consists of:

- `settings.yml` – Global settings for the arrow system (e.g., velocity, gravity, sound).
- `items/` – Folder containing individual arrow definitions (`*.yml` files).

Each file in the `items/` directory defines a single custom arrow item.

---

## ⚙ How It Works

- Each arrow is a standalone item with attributes like name, lore, material, effects, damage, and visual/audio cues.
- Arrow behavior can be split between:
  - **on-fly-actions**: While in motion.
  - **on-hit-actions**: When it collides with a target or block.

You can target:
- Specific mobs or players.
- Groups via radius.
- The shooter or projectile itself.

---

## 🧪 Example Arrow Items

The following example arrow files are included by default and **explained in detail** on their own pages:

- [[arrow_explosive.yml|Arrows: Explosive Arrow]]
- [[arrow_flame.yml|Arrows: Flame Arrow]]
- [[arrow_pierce.yml|Arrows: Pierce Arrow]]
- [[snowball_explosive.yml|Arrows: Explosive Snowball]]
- [[uncommon-magic-ammunition.yml|Arrows: Uncommon Magic Ammunition]]

Each page walks through the full YAML file and explains what each field does and how the item behaves in-game.

---

## 🔁 Related Features

- Arrows can trigger:
  - Particles
  - Sounds
  - Custom damage
  - Stat bonuses
  - Class or level requirements
  - Skills (requires [[Fabled|https://github.com/magemonkeystudio/fabled/wiki]])

- Arrows can also interact with other modules like [[Modules: Skills|module-skills]] and [[Modules: Damage|item_stats-damage]].

---

Return to: [[Home|home]]
