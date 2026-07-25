# Fortify

Fortify stones protect socketing attempts for selected modules and target levels.

## Files

- Settings: `modules/fortify/settings.yml`
- Stones: `stone_essence.yml`, `stone_gem.yml`, `stone_refine.yml`, `stone_rune.yml` in `items/`

- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/fortify)

## Commands and permissions

- `fortify fortify` — `divinity.fortify.cmd.fortify`
- `fortify unfortify` — `divinity.fortify.cmd.unfortify`
- `fortify reload` and shared item commands — `divinity.admin`

## Configuration and example

`protection.modules` limits a stone to one or more module IDs. `chance-by-level` is the protection chance at each stone level.

## Administrator notes

- A fortify stone protects only the module IDs listed under `protection.modules`; verify those IDs match the installed modules.
- Calculate the effective chance at every stone level and test both protected and unprotected failure paths.
- Check whether repeated fortification or removal can stack, refund, or preserve protection in unintended ways.
- Back up test items before using `fortify` or `unfortify` commands on production equipment.

<details>
<summary><code>items/stone_essence.yml</code> — bundled essence protection stone</summary>

```yaml
material: COAL
name: 'Fortify Stone'
tier: common
level:
  min: 1
  max: 10
uses-by-level:
  '1': 1
  '5': 2
  '10': 3
protection:
  modules:
    - essences
  chance-by-level:
    '1': 15
    '5': 35
    '10': 60
target-requirements:
  type:
    - WEAPON
    - ARMOR
```

</details>

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
