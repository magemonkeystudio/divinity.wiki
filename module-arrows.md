# 🏹 Arrows Module

The **Arrows** module allows you to create powerful custom arrows with unique properties like explosion, fire, poison, and teleport effects. Arrows can be customized through configuration files and integrated into loot tables or shops.

> 🎯 **Note:** This module requires players to use specific custom arrows rather than normal vanilla arrows.

---

## ⚙️ How It Works

- **Custom Arrow Items** are defined and registered automatically by the module.
- Each arrow type can have:
  - Custom damage types (fire, ice, poison, etc.)
  - Special on-hit effects (explosions, teleportation, buffs/debuffs)
  - Lore, stats, and other item metadata.
- Arrows must be assigned using **Divinity's item systems** such as drops, shops, or crafting — they are *not* naturally craftable like vanilla arrows.

---

## 🛠️ Configuration Files

| File | Purpose | Location |
|------|---------|----------|
| [[arrows/arrows.yml|arrows.yml]] | Main configuration for all custom arrows, including stats, effects, and appearance. | `/divinity/arrows/arrows.yml` |
| [[arrows/settings.yml|settings.yml]] | Module settings, such as enabling/disabling specific arrow types globally. | `/divinity/arrows/settings.yml` |

> 📂 **Note:** Configuration files are located in the `/divinity/arrows/` folder.

---

## 📜 Usage Tips

- Arrows can be added to **loot tables**, **shop inventories**, or given via **commands**.
- Some custom effects (like teleportation or explosions) might require specific permissions or bypass protections (WorldGuard, etc.).
- Always make sure your server has **Divinity** and its dependency **Codex** installed and properly configured.

---

## 🔗 Related Pages

- [[Items Overview|items-overview]]
- [[Loot Configuration|loot]]
- [[Damage Types|damage-types]]

