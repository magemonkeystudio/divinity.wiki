## Overview
The item generator uses an in game editor to create your items.
* Use the **`/itemgenerator create <id>`** command to create your items.
* Use the **`/itemgenerator edit <id>`** command to edit your items.
---
## Commands

| COMMAND            | ARGUMENTS                     | DESCRIPTION                 | P | PERM              |
|--------------------|-------------------------------|-----------------------------|---|-------------------|
| /itemgenerator get  | [id] [level] [amt]            | Get module item.             | Y | divinity.admin     |
| /itemgenerator give | [player] [id] [level] [amt]   | Give module item to player.  | N | divinity.admin     |
| /itemgenerator drop | [world] [x] [y] [z] [id] [level] [amt] | Drop module item at location.| N | divinity.admin     |
| /itemgenerator list | -                             | List module items.           | N | divinity.admin     |
| /itemgenerator create | <id>                        | Create an item.              | Y | divinity.admin     |
| /itemgenerator edit | <id>                          | Modify the item.             | Y | divinity.admin     |

---

## Permissions

| PERM                   | DESCRIPTION                   |
|------------------------|-------------------------------|
| divinity.itemgenerator  | Full access to ItemGenerator.  |
| divinity.itemgenerator.cmd | Access all ItemGenerator cmd.|
