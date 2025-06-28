# ✨ Editor: Fabled Attributes

The **Fabled Attributes** option integrates with the [Fabled plugin](https://www.spigotmc.org/resources/fabled-an-rpg-engine-by-magemonkey-studio-formerly-proskillapi.91913/) to add scalable RPG-style attributes to items. These attributes offer bonus stat values and support level scaling, custom display formats, and progression-based gear design.

> 🧠 This feature requires the **Fabled plugin**:
> - 🔗 [Fabled Wiki](https://github.com/magemonkeystudio/fabled/wiki)
> - 📥 [Fabled on Spigot](https://www.spigotmc.org/resources/fabled-an-rpg-engine-by-magemonkey-studio-formerly-proskillapi.91913/)

---

## 📁 Where Attributes Are Defined

Fabled attributes are configured in:

```
plugins/Fabled/attributes.yml
```

➡️ See the [Fabled Wiki](https://github.com/magemonkeystudio/fabled/wiki) for full configuration details.

---

## ⚙️ What the Editor Lets You Modify

In the Item Generator Editor:

- Choose which Fabled attributes can roll
- Set a minimum and maximum number of rolls
- Define per-attribute roll chances
- Assign min/max stat values
- Apply level-based scaling using `scale-by-level`
- Customize display using `lore-format`

---

## 📄 Example (Item Generator File)

```yaml
fabled-attributes:
  minimum: 1
  maximum: 4
  lore-format:
    - '%FABLED_ATTRIBUTE_VITALITY%'
    - '%FABLED_ATTRIBUTE_SPIRIT%'
    - '%FABLED_ATTRIBUTE_INTELLIGENCE%'
  list:
    vitality:
      chance: 20.0
      scale-by-level: 1.025
      min: 3.0
      max: 6.25
    spirit:
      chance: 20.0
      scale-by-level: 1.025
      min: 1.1
      max: 1.25
    intelligence:
      chance: 10.0
      scale-by-level: 1.025
      min: 2.5
      max: 4.0
      flat-range: false
```

---

## 🧾 Explanation of Fields

| Field             | Description |
|------------------|-------------|
| `minimum` / `maximum` | Number of Fabled attributes that can roll. |
| `chance`         | % chance for a specific attribute to roll. |
| `scale-by-level` | Multiplies the attribute value based on item level. |
| `min` / `max`    | Value range if the attribute is selected. |
| `flat-range`     | If true, uses a fixed value instead of a range. |
| `lore-format`    | Controls how the attributes appear in item lore. |

---

## 🔧 Placeholders

```
%FABLED_ATTRIBUTE_{ATTRIBUTE_NAME}%
```

Examples:
- `%FABLED_ATTRIBUTE_VITALITY%`
- `%FABLED_ATTRIBUTE_INTELLIGENCE%`

---

## 🧪 Use Case

- Add magical traits and stat modifiers to RPG gear
- Create build-specific item drops with targeted attributes
- Support level-scaling progression systems

---

Return to: [[Item Generator Module|module-item_generator]]
