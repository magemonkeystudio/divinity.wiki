# 🔧 Dismantle Module

The **Dismantle** module allows players to break down equipment into materials, resources, or other configured rewards through a GUI interface. It provides a structured system for salvaging unwanted items and converting them into valuable components.

---

## 🛠️ Features

- Fully in-game GUI to manage dismantling.
- Supports free or paid dismantling (per item or in bulk).
- Message and cost customization supported via language files.
- Flexible configuration (presumed to exist via settings file).

---

## 🖥️ GUI Access & Usage

To open the dismantle GUI, use:

```
/dismantle
```

To open the GUI for another player:

```
/dismantle <player> true|false
```

---

## 💬 Message Examples

These messages appear during dismantling operations:

| Message Key                          | Description                                           |
|-------------------------------------|-------------------------------------------------------|
| `Dismantle_Cmd_Open_Desc`           | "Open Dismantle GUI" — Used in command help.         |
| `Dismantle_Cmd_Open_Usage`          | Describes how to use the `/dismantle` command.       |
| `Dismantle_Cmd_Open_Done_Others`    | Message shown when GUI is opened for another player. |
| `Dismantle_Error_TooExpensive`      | Shown when the player cannot afford the cost.        |
| `Dismantle_Dismantle_Single_Free`   | Success message for free single-item dismantle.      |
| `Dismantle_Dismantle_Single_Paid`   | Success message for paid single-item dismantle.      |
| `Dismantle_Dismantle_Many_Free`     | Success message for free bulk dismantle.             |
| `Dismantle_Dismantle_Many_Paid`     | Success message for paid bulk dismantle.             |

---

## 📋 Notes on Requirements and Costs

While exact configuration is not shown in the code, dismantling behavior is likely defined in a module settings file. Based on typical plugin structure, you can expect:

- Material rewards defined per item or tier.
- Currency cost per dismantle.
- Blacklist/whitelist support.
- Optional confirmation UI.

---

## 🔐 Permissions

| Node                         | Description                                       |
|------------------------------|---------------------------------------------------|
| `divinity.dismantle`         | Allows access to the `/dismantle` command.       |
| `divinity.dismantle.others`  | Allows opening the GUI for another player.       |

---

## 📎 Related Modules

- [[module-extractor]] — For extracting sockets or gems.
- [[module-repair]] — For repairing items instead of dismantling.
- [[module-loot]] — Useful for defining what dismantling can yield.

---

Return to: [[Modules|home]]
