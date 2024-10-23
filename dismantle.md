## Commands

| **COMMAND**            | **ARGUMENTS**                           | **DESCRIPTION**                                     | **PLAYER ONLY** | **PERMISSIONS**                         |
|------------------------|-----------------------------------------|-----------------------------------------------------|-----------------|-----------------------------------------|
| /dismantle open         | -                                       | Opens Dismantle GUI.                                | Yes             | quantumrpg.dismantle.cmd.open           |
| /dismantle open [player]| [player]                                | Opens Dismantle GUI to specified player.            | No              | quantumrpg.dismantle.cmd.open           |
| /dismantle open [player] [force(true/false)] | [player] [force(true/false)] | Force opens Dismantle GUI to specified player.      | No              | quantumrpg.dismantle.cmd.open           |
| /dismantle get          | [id] [level] [amount]                   | Get specified module item.                          | Yes             | quantumrpg.admin                        |
| /dismantle give         | [player] [id] [level] [amount]          | Give specified module item to a player.             | No              | quantumrpg.admin                        |
| /dismantle drop         | [world] [x] [y] [z] [id] [level] [amount]| Drop specified module item at specified location.   | No              | quantumrpg.admin                        |
| /dismantle list         | -                                       | List of all module items.                           | No              | quantumrpg.admin                        |

---

## Permissions

| **PERMISSION**                 | **DESCRIPTION**                             |
|--------------------------------|---------------------------------------------|
| quantumrpg.dismantle           | Full access to Dismantle module.            |
| quantumrpg.dismantle.cmd       | Access to all Dismantle commands.           |
| quantumrpg.dismantle.gui       | Allows using the Dismantle GUI.             |
