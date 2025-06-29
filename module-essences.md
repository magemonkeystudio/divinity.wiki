# ✴️ Essences Module

The **Essences** module defines magical essences — special items used for enchanting, crafting, upgrades, and other modular systems. Each essence is defined with its appearance, rarity, and potential uses.

---

## 📁 File Location

Essence files are saved in:

```
plugins/Divinity/modules/essences/
```

Each YAML file defines one essence type (e.g., `fire.yml`, `wind.yml`, `primal.yml`).

---

## 🧪 Essence Format

```yaml
material: BLAZE_POWDER
name: '&cFire Essence'
tier: rare
lore:
  - '&7Used to upgrade fire-aligned equipment.'
  - '&8Can be socketed into weapons or armor.'

glow: true
custom-model: 12
```

---

## 🔑 Fields

| Field           | Description                                              |
|------------------|----------------------------------------------------------|
| `material`       | Bukkit material for the item (e.g., `BLAZE_POWDER`)      |
| `name`           | Display name (supports color codes)                      |
| `tier`           | Tier used for sorting, coloring, and filtering           |
| `lore`           | Description lines shown in item tooltips                 |
| `glow`           | Whether the essence has an enchantment glow              |
| `custom-model`   | Optional CustomModelData integer (for texture packs)     |

---

## 🧰 Example Essences

### Fire Essence
```yaml
material: BLAZE_POWDER
name: '&cFire Essence'
tier: rare
lore:
  - '&7Used to enhance fire gear.'
glow: true
```

### Primal Essence
```yaml
material: NETHER_STAR
name: '&dPrimal Essence'
tier: legendary
lore:
  - '&7A mysterious magical source.'
custom-model: 102
```

---

## ⚙️ Usage

Essences are commonly used in:
- **Crafting recipes** (defined via the Crafting module)
- **Socketing** or **Infusion systems**
- **Dismantling rewards**
- **Mob drops** (see [[Drops|module-drops]])
- **Item upgrades** or special actions

Usage is defined by how other modules reference these items. The essence files themselves only define how the item looks and behaves when given to the player.

---

## 💡 Tips

- Use `glow: true` for essence rarity indication or visual distinction.
- Use `custom-model` to support resource pack visuals.
- Combine with the [[Socketing|module-socketing]] or [[Crafting|module-crafting]] modules to make essences meaningful.

---

## 📚 Related Pages

- [[Modules Hub|modules]]
- [[Crafting|module-crafting]]
- [[Drops|module-drops]]
- [[Socketing|module-socketing]]
