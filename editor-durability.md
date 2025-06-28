# 🛠️ Editor: Durability

The **Durability** option sets the raw damage value on the generated item.

## How to Use
- Click the **Durability** icon in the editor.
- Enter a damage **value** (not a percent).
  - `0` = new item (full durability)
  - Higher values = more damage (closer to breaking)

## Behavior
- Directly sets durability via `ItemMeta#setDamage(int)`.
- Max durability is based on the material type.
- Setting damage higher than the material’s max will result in breakable/spawn-broken items.

## Tips
- Use for damaged, worn, or cursed items.
- If combined with `Unbreakable`, the item will retain the damaged appearance but not break.

Return to: [[Item Generator Module|module-item_generator]]
