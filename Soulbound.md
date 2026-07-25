# 25 — Soulbound

Soulbound binds items to a player and can mark them untradeable when picked up or interacted with.

## Files

- Settings only: [modules/soulbound/settings.yml](../../src/main/resources/modules/soulbound/settings.yml)

## Commands and permissions

- soulbound soul — divinity.soulbound.cmd.soul
- soulbound untradeable — divinity.soulbound.cmd.untradeable
- soulbound reload — divinity.admin

## Configuration and example

bind-to-player decides which events apply binding. interact.blocked-commands protects the item from market/auction commands. drop-on-death is false in the bundled defaults.

<details>
<summary>settings.yml — bundled binding behavior</summary>

~~~yaml
item-requirements:
  soulbound:
    enabled: true
    name: Soulbound
  untradeable:
    enabled: true
    name: Trade State
bind-to-player:
  on-item-drop: true
  on-item-pickup: true
  on-item-click: true
  on-item-interact: true
interact:
  allow-drop: true
  drop-on-death: false
  blocked-commands:
    - 'market'
    - 'auc'
    - 'ah'
~~~

</details>
