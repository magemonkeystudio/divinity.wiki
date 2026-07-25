# Active Items

Active Items are click-triggered items with configured actions, cooldowns, variables, requirements, and level-based charges.

## Files

- `modules/active_items/settings.yml`
- `modules/active_items/items/`
- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/active_items)

## Commands and permissions

Alias: `activeitems`.

The shared `list`, `get`, `give`, `drop`, and `reload` commands require `divinity.admin`.

## Configuration

`usage.RIGHT` defines a right-click trigger. `variables-by-level` supplies placeholders such as `%var_lvl%` and `%var_durtick%`; `uses-by-level` becomes the item's charge count.

## Administrator notes

- Action executors can apply effects, damage entities, or dispatch commands. Review every executor before accepting third-party item files.
- Add cooldowns and target requirements to prevent spam, unintended PvP use, and high particle or command load.
- Item IDs come from filenames. Renaming a file can break commands, drops, or other content that references that ID.
- Test every click type, level, requirement failure, cooldown, final charge, full inventory, death, and reconnect.
- Use `activeitems get <id>` for a controlled test item and reload only after the YAML validates.

<details>
<summary><code>items/scroll_of_attack.yml</code> - bundled action item</summary>

```yaml
material: MAP
name: 'Scroll of Attack'
tier: common
level:
  min: 1
  max: 3
uses-by-level:
  '1': 1
  '2': 2
  '3': 3
variables-by-level:
  '1':
    lvl: 1
    durTick: 600
usage:
  RIGHT:
    cooldown: 1
    actions:
      default:
        target-selectors:
          self:
            - '[SELF]'
        action-executors:
          - '[POTION] ~name: INCREASE_DAMAGE; ~amount: %var_lvl%; ~duration: %var_durtick%; ~target: self;'
```

</details>

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
