# 13 — Identify

Identify reveals hidden information on generated items using configured tomes or identify items.

## Files

- Settings: [`modules/identify/settings.yml`](../../src/main/resources/modules/identify/settings.yml)
- Items: [`items/common.yml`](../../src/main/resources/modules/identify/items/common.yml)
- Tomes: `common.yml`, `rare.yml` in [`tomes/`](../../src/main/resources/modules/identify/tomes/)

## Commands and permissions

- `identify identify` — `divinity.identify.cmd.identify`
- `identify reload` and shared item commands — `divinity.admin`

## Configuration and example

An identify item points to the generated item module and ID using `item-module` and `item-id`. `applicable-tomes` lists the tomes that can reveal it.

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
