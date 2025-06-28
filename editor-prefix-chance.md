# 🎲 Editor: Prefix Chance

The **Prefix Chance** option controls the probability that a prefix will be added to the item during generation.

## How to Use
- Click the **Prefix Chance** icon in the editor.
- Enter a number from `0` to `100` (percent chance).

## Behavior
- A random roll is made at generation.
- If the roll succeeds, a prefix is applied using the available affix name files.
- If the roll fails, no prefix is applied.

## Notes
- This only affects whether a prefix **is added** — not what that prefix is.
- Prefix content must be edited manually.

### Editing Prefix Names
Prefix names are stored in text files at:

```
/plugins/Divinity/modules/item_generator/resources/names/prefixes/
```

These are divided into:
- `/materials/` – e.g., `diamond_sword.txt`
- `/tiers/` – e.g., `common.txt`
- `/types/` – e.g., `axe.txt`

Each file can contain multiple lines. One is selected at random when generating a prefix.

Return to: [[Item Generator Module|module-item_generator]]
