# 📜 Editor: Lore

The **Lore** option allows you to define static, custom lines that appear beneath the item’s name. This lore is inserted wherever the `%GENERATOR_LORE%` placeholder is used in your final lore format.

## How Lore Works

Item lore is assembled from multiple sources and placed according to the configured lore template (typically in a language or YAML config). This editor section only controls the `%GENERATOR_LORE%` portion.

### Common Lore Placeholders Used in Templates

- `%GENERATOR_LORE%` – Inserts the custom lines you define here.
- `%GENERATOR_STATS%` – Auto-filled with stat descriptions.
- `%GENERATOR_REQUIREMENTS%` – Lists requirements like level or tags.
- `%GENERATOR_ABILITIES%` – Shows ability info.
- `%GENERATOR_SOCKETS%` – Lists gem/essence/rune slots.
- `%GENERATOR_PREFIX%` / `%GENERATOR_SUFFIX%` – Inserts lore for affixes.
- `%GENERATOR_SKILLS%` – Inserts any skill-based effects.

## How to Use
- Click the **Lore** icon in the editor.
- You’ll see a list of current static lore lines.
- Use the UI to:
  - **Add** a line of custom lore
  - **Edit** an existing line
  - **Remove** a line you no longer want

## Formatting
- Supports Minecraft color and format codes (e.g., `&7`, `&o`, `&c`).
- Lines appear exactly as written unless your lore template modifies order.

## Example Custom Lore
```
&7An ancient tool of war.
&oSaid to be cursed by the fallen.
```

## Tips
- Only use this section for flavor or fixed text.
- Avoid repeating information shown by placeholders like `%GENERATOR_STATS%`.
- Use this in combination with your configured lore layout.

Return to: [[Item Generator Module|module-item_generator]]
