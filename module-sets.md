# 🛡️ Sets Module

The Sets module allows you to create powerful item sets that grant bonuses when equipped together. You can define armor sets, weapons, or hybrids, and specify abilities or effects that activate when a player wears multiple matching items.

---

## 📁 File Structure

All item-based configurations for sets are stored in:

```
plugins/Divinity/modules/sets/items/
```

- [`coldarmorset.yml`](sets-coldarmorset)
- [`slashingaxe.yml`](sets-slashingaxe)
- [`thorny.yml`](sets-thorny)
- [`wildcat.yml`](sets-wildcat)

Settings for the module are located in:

```
plugins/Divinity/modules/sets/settings.yml
```

- [`settings.yml`](sets-settings)

---

## 🧾 Commands

| Command           | Description            |
|------------------|------------------------|
| `/sets help`     | Show help page.        |
| `/sets reload`   | Reload the module.     |

---

## 🔐 Permissions

| Permission Node       | Description                       |
|------------------------|-----------------------------------|
| `divinity.sets.help`   | Access the help command.          |
| `divinity.sets.reload` | Permission to reload the module.  |
| `divinity.sets.*`      | Grants all Sets module commands.  |

---

## 📄 Subpages

- [⚙️ settings.yml](sets-settings) — Main configuration for the module.
- [❄️ coldarmorset.yml](sets-coldarmorset) — Ice-themed armor set.
- [🪓 slashingaxe.yml](sets-slashingaxe) — A powerful axe weapon set.
- [🌿 thorny.yml](sets-thorny) — Nature-themed equipment.
- [🐾 wildcat.yml](sets-wildcat) — Feral gear with mobility bonuses.

---

## 🔗 Back to Modules

[← Return to Modules List](../Home)
