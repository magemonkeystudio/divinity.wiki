# Party

Party adds invitations, party chat, shared experience and drops, rolling, and teleporting.

## Files

- Settings only: modules/party/settings.yml

- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/party)

## Commands and permissions

Alias: party.

| Command | Permission |
|---|---|
| party create, join, leave, chat, invite, menu, roll, tp, drop, exp | matching divinity.party.cmd.* node |
| party kick, disband | matching divinity.party.cmd.* node |
| party reload | divinity.admin |

The bundled defaults grant normal players the party feature and its player commands; keep administrative party controls separate in the permission plugin.

## Configuration and example

party.max-size, invite/teleport cooldowns, hooks, and size-permissions control party rules. Quest and level hooks require the corresponding integrations.

## Administrator notes

- Party size permissions, teleport cooldowns, shared experience, and drop modes affect progression and economy; test them together.
- Enable level and quest hooks only when the selected integration is installed and compatible.
- Test leader logout, disband, invite timeout, cross-world teleport, combat restrictions, death, reconnect, and server restart.
- Grant moderation-sensitive commands such as `kick` and `disband` through explicit `divinity.party.cmd.*` nodes.

<details>
<summary>settings.yml — bundled party rules</summary>

~~~yaml
party:
  max-size: 6
  leader-leave-disband: false
  invite-timeout: 60
  quit-auto-leave: false
  tp-cooldown: 60
chat:
  enabled: true
  format: '&9[Group] &l{player}: &7{message}'
size-permissions:
  vip: 8
  premium: 10
hooks:
  level-plugins:
    enabled: true
    balance-exp:
      enabled: true
      max-distance: 25
~~~

</details>

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
