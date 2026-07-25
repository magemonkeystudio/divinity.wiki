# Money

Money provides itemized currency that can be given, dropped, and consumed by the economy integration.

## Files

- Settings: modules/money/settings.yml
- Item: modules/money/items/money.yml

- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/money)

## Commands and permissions

Alias: moneymodule. Shared list, get, give, drop, and reload commands require divinity.admin.

## Configuration and example

The resource item needs a material for module handling, but the money value is controlled by money.min, money.max, and allow-decimals.

## Administrator notes

- Confirm Vault and the intended economy provider are active before distributing money items.
- Administrative `get`, `give`, and `drop` commands mint currency; restrict `divinity.admin` and audit scripted rewards.
- Choose decimal behavior deliberately and test minimum, maximum, rounding, stacked items, and negative or malformed values.
- Review Money together with Drops, Loot, Worth, Repair, merchants, and Sell to prevent circular profit loops.

<details>
<summary>items/money.yml — bundled money item</summary>

~~~yaml
# Due to how this plugin handles modules a material is required even though no
# material will drop when giving money.
material: GOLD_NUGGET
name: 'Money'
lore:
  - '&6Gives you money'
tier: common
money:
  min: 1
  max: 10
  allow-decimals: false
level:
  min: 1
  max: 1
~~~

</details>

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
