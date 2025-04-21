# 📜 Commands

These are the **base admin commands** used for development, testing, and configuration.  
You can find **module-specific commands** documented on their respective module pages.

> ⚠️ The commands for setting stats to items are intended **only for testing**.  
> Players should receive properly configured items through the Divinity modules.

---

## 🧪 Attribute & Meta Commands

| Command | Description | Permission |
|--------|-------------|------------|
| `/divinity buff [player] [damage/defense/stat] [id] [amount] [duration]` | Add a temporary attribute buff to a player. | `divinity.admin` |
| `/divinity modify` | Modify the metadata of the item in your hand. | `divinity.admin` |
| `/divinity set stat <type> <value> <position>` | Set an attribute stat on the item. | `divinity.admin` |
| `/divinity set level <number> <position>` | Add level requirements to an item. | `divinity.admin` |
| `/divinity set class <class1,class2,...> [position]` | Add class requirements to an item. | `divinity.admin` |
| `/divinity set damage <type> <min> <max> [position]` | Add damage type and range to an item. | `divinity.admin` |
| `/divinity set defense <type> <value> [position]` | Add defense stat to an item. | `divinity.admin` |
| `/divinity set ammo <type> [position]` | Assign an ammo type to a bow or crossbow. | `divinity.admin` |
| `/divinity hand <type> [position]` | Set hand type: one-handed or two-handed. | `divinity.admin` |
| `/divinity set socket <type> [position]` | Add an empty socket slot to an item. | `divinity.admin` |

---

## 🔄 Utility Commands

| Command | Description | Permission |
|--------|-------------|------------|
| `/divinity reload` | Reloads all configuration files. | `divinity.admin` |

---

## 🔗 Related

- [[Permissions|permissions]]
- [[Placeholders|placeholders]]
