# Magic Dust

Magic Dust improves success rates for socketing and other configured item operations.

## Files

- Settings: modules/magic_dust/settings.yml
- Items: essence_dust.yml, gemic_dust.yml, red_dust.yml, runic_dust.yml, universal_dust.yml in modules/magic_dust/items/

- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/magic_dust)

## Commands and permissions

- magicdust open [player] — divinity.magicdust.cmd.open
- GUI access — divinity.magicdust.gui
- Shared list, get, give, drop, and reload — divinity.admin

## Configuration and example

rate-increasing.max-value and values-by-level control the dust strength. Target requirements can restrict dust to a module, item type, tier, or level.

## Administrator notes

- `rate-increasing.max-value` is a hard balance control; ensure no dust or stacked workflow can exceed the intended cap.
- Target module IDs and level ranges are exact references. Universal dust should be reviewed more strictly than module-specific dust.
- If a paid GUI is enabled, verify Vault, prices, refunds, insufficient funds, and disconnect behavior.
- Test applying dust at zero, near-cap, and cap values, including stacked source items and full inventories.

<details>
<summary>items/essence_dust.yml — bundled essence dust</summary>

~~~yaml
material: GLOWSTONE_DUST
name: 'Essence Magic Dust'
tier: common
level:
  min: 1
  max: 5
uses-by-level:
  '1': 1
  '3': 2
rate-increasing:
  max-value: 80
  values-by-level:
    '1': 1
    '2': 2
    '3': 3
    '4': 4
    '5': 5
target-requirements:
  type:
    - '*'
  module:
    - essences
~~~

</details>

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
