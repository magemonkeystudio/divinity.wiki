# 01 - Global Configuration

Main file: `plugins/Divinity/config.yml`

## What it controls

| Section | Use it for |
|---|---|
| `divinity` | language, aliases, and chat prefix |
| `data` | autosave, SQLite/MySQL connection, and purge settings |
| `tiers` | stable tier IDs, colors, and display names |
| `modules` | global module overrides; `{ }` means use module defaults |
| `item-sub-types` | specific classifications such as `sword`, `helmet`, or `bow` |
| `item-groups` | broad classifications such as `WEAPON`, `TOOL`, and `ARMOR` |

## First changes to make

- Keep `data.storage.type: sqlite` for a single server with no database service.
- Change `data.storage.*` together when moving to MySQL.
- Add new tier IDs instead of renaming tiers already used by item files.
- Use the existing aliases (`div`, `prorpgitems`, `rpgitems`, `rpgi`, `quantumrpg`, `qrpg`) when testing compatibility.
- Treat material groups as API: item requirements refer to names such as `WEAPON` and `ARMOR`.

## Administrator notes

- Stop the server and back up the complete Divinity data folder before changing `data.storage`. Copying configuration does not migrate existing player data between SQLite and MySQL.
- Keep database credentials out of screenshots, support pastes, and public repositories. Restrict the database account to Divinity's database.
- Test `data.purge` on a backup first. Purged player records cannot be reconstructed from configuration files.
- Tier IDs, item subtype IDs, item group IDs, and module IDs are references. Renaming them can invalidate existing items or dependent module content.
- Leave `modules: { }` unchanged unless the installed build explicitly documents an override. Module behavior remains in each `modules/<module>/settings.yml`.

## Example: adding a tier and a subtype

<details>
<summary><code>config.yml</code> — real structure from the bundled resource</summary>

```yaml
divinity:
  lang: en
  command-aliases: div,prorpgitems,rpgitems,rpgi,quantumrpg,qrpg
  prefix: Divinity

data:
  auto-save: 15
  storage:
    type: sqlite

tiers:
  rare:
    color: '&a'
    name: '%TIER_COLOR%Rare'
  mythic:
    color: '&5'
    name: '%TIER_COLOR%Mythic'

item-sub-types:
  sword:
    name: Sword
    materials:
      - WOODEN_SWORD
      - DIAMOND_SWORD

item-groups:
  WEAPON:
    name: Weapon
    materials:
      - DIAMOND_SWORD
      - BOW
```

</details>

## Reloading and validation

Reload the affected module after changing its files. For global changes, a full server restart is safer because storage, tiers, and item classifications can be referenced during module startup.

See also: [06 - Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions), [03 - Item Stats](https://github.com/magemonkeystudio/divinity/wiki/03-Item-Stats), and [07 - Troubleshooting](https://github.com/magemonkeystudio/divinity/wiki/07-Troubleshooting).
