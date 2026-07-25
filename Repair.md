# Repair

Repair restores durability through experience, materials, Vault money, or an anvil interaction.

## Files

- Settings: modules/repair/settings.yml
- Item: modules/repair/items/sample_tool.yml

- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/repair)

## Commands and permissions

- rpgrepair open [player] — divinity.repair.cmd.open
- GUI access — divinity.repair.gui
- Shared item commands and reload — divinity.admin

## Configuration and example

Enable or disable repair types under repair.types. Material groups map ingredients to eligible target materials; anvil.enabled and open-action control anvil support.

## Administrator notes

- EXP, MATERIAL, and VAULT repair types are independent. Disable any method that is not intentionally balanced.
- Material wildcards such as `DIAMOND_*` and `IRON_*` can match more items after Minecraft updates; review them after upgrades.
- Vault repair requires a working economy provider. Test insufficient funds, rounding, and provider outages.
- Test anvil interaction, custom durability, unbreakable items, zero durability, stacked tools, full inventories, and GUI cancellation.

<details>
<summary>items/sample_tool.yml — bundled repair tool</summary>

~~~yaml
material: IRON_AXE
name: 'Repair Tool'
tier: common
level:
  min: 1
  max: 5
uses-by-level:
  '1': 1
  '2': 3
repair-by-level:
  '1': 10
  '2': 20
  '3': 30
  '4': 40
  '5': 50
target-requirements:
  type:
    - 'WEAPON'
    - 'ARMOR'
  module:
    - '*'
~~~

</details>

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
