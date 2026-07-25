# Sets

Sets group equipment into named collections and grant bonuses when a player wears enough elements.

## Files

- Settings: modules/sets/settings.yml
- Set item: modules/sets/items/wildcat.yml

- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/sets)

## Commands and permissions

- Alias: sets
- sets reload — divinity.admin

## Configuration and example

elements maps set slots to material lists. bonuses.by-elements-amount activates bonuses at thresholds and can add item stats, damage/defense types, potion effects, and lore.

## Administrator notes

- Set elements match configured materials and names; verify ordinary or third-party equipment cannot activate bonuses accidentally.
- Calculate every threshold together with gems, classes, refinements, and base item stats.
- Entity stat refresh is controlled by the engine update interval, so test equip/unequip latency and rapid armor swaps.
- Renaming a set file or element key can affect existing item lore and references; test old and newly generated pieces.

<details>
<summary>items/wildcat.yml — bundled Wild Cat set</summary>

~~~yaml
name: '&eWild Cat Set'
prefix: '&a&fBroken '
suffix: 'of Wild Cat'
elements:
  helmet:
    materials:
      - GOLDEN_HELMET
    name: '%prefix%Helmet %suffix%'
  chestplate:
    materials:
      - GOLDEN_CHESTPLATE
    name: '%prefix%Chestplate %suffix%'
bonuses:
  by-elements-amount:
    '2':
      item-stats:
        MAX_HEALTH: 10.0
        PVE_DAMAGE: 25
      potion-effects:
        SPEED: 1
~~~

</details>

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
