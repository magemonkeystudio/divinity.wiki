# Classes

Classes provide class selection, subclasses, levels, skills, aspects, mana, and class-driven attributes.

## Files

- `modules/classes/settings.yml`
- `modules/classes/classes/`
- `modules/classes/leveling.yml`
- `modules/classes/aspects.yml`
- `modules/classes/combo.yml`
- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/classes)

## Commands and permissions

Aliases: `class`, `classes`, `skill`, and `skills`.

| Commands | Permission |
|---|---|
| `select`, `skills`, `aspects`, `stats`, `cast` | matching `divinity.classes.cmd.*` node |
| `addskill`, `addexp`, `addlevel` | matching `divinity.classes.cmd.*` node |
| `addaspectpoints`, `addskillpoints` | matching `divinity.classes.cmd.*` node |
| `setclass`, `reset`, `resetaspectpoints`, `resetskillpoints` | matching `divinity.classes.cmd.*` node |

`divinity.classes` groups the module permissions. Configured class access can use `divinity.classes.class.<class-id>`.

## Configuration

`selection` controls the class GUI and cooldown. Each class defines its own level curve, attributes, aspects, mana, actions, and optional subclasses.

## Administrator notes

- Back up player data before changing class IDs, level curves, subclass relationships, skills, or point awards.
- Class IDs come from filenames and are persistent references in player data, requirements, commands, and integrations.
- `actions-on-select` and `actions-on-level` can dispatch console commands. Audit imported class files as privileged automation.
- Test permissions with a non-operator account, including class-specific nodes when `permission-required` is enabled.
- Validate class selection, level-up, skill/aspect spending, reset commands, subclass transition, death, logout, and restart persistence.

<details>
<summary><code>classes/archer.yml</code> - bundled class progression</summary>

```yaml
name: '&aArcher'
permission-required: false
leveling:
  start-level: 1
  max-level: 10
  start-exp: 30
  exp-formula: '%exp% * 1.13'
  skill-points: 2
  aspect-points: 1
sub-class:
  sub-classes:
    - archer_fire
    - archer_ice
  level-to-change: 10
mana:
  name: '&9Mana'
  regen-of-max: 2.3
attributes:
  MAX_HEALTH:
    start-value: 20.0
    per-level-value: 0.5
    max-value: -1.0
```

</details>

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
