# Identify

Identify reveals hidden information on generated items using configured tomes or identify items.

## Files

- Settings: `modules/identify/settings.yml`
- Items: `items/common.yml`
- Tomes: `common.yml`, `rare.yml` in `tomes/`

- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/identify)

## Commands and permissions

- `identify identify` — `divinity.identify.cmd.identify`
- `identify reload` and shared item commands — `divinity.admin`

## Configuration and example

An identify item points to the generated item module and ID using `item-module` and `item-id`. `applicable-tomes` lists the tomes that can reveal it.

## Administrator notes

- `item-module`, `item-id`, and `applicable-tomes` are exact references. Renaming a generator or tome file requires updating identify content.
- Test unidentified items created before and after configuration changes; existing item metadata may preserve old references.
- Use disposable copies when testing identification so a parsing or requirement error cannot strand valuable items.
- Verify every tier and level range has at least one applicable tome and a reachable acquisition path.

<details>
<summary><code>items/common.yml</code> — bundled unidentified item</summary>

```yaml
name: '&kUndentified Item'
tier: common
item-flags:
  - '*'
level:
  min: 1
  max: 25
item-module: item_generator
item-id: common
applicable-tomes:
  - common
  - rare
target-requirements:
  type:
    - '*'
  module:
    - '*'
```

</details>

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
