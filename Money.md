# 18 — Money

Money provides itemized currency that can be given, dropped, and consumed by the economy integration.

## Files

- Settings: [modules/money/settings.yml](../../src/main/resources/modules/money/settings.yml)
- Item: [modules/money/items/money.yml](../../src/main/resources/modules/money/items/money.yml)

## Commands and permissions

Alias: moneymodule. Shared list, get, give, drop, and reload commands require divinity.admin.

## Configuration and example

The resource item needs a material for module handling, but the money value is controlled by money.min, money.max, and allow-decimals.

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
