# 🧬 Editor: Level

The **Level** option sets the minimum and/or maximum level range that the item can roll with when it’s generated. This is useful for controlling progression and enabling stat scaling.

## How to Use
- Click the **Level** icon in the editor.
- Input:
  - **Minimum Level**
  - **Maximum Level**

These values determine the valid level range when this item is generated (e.g., from a loot table, mob drop, or command).

## Stat Scaling with Level

If a stat on the item is configured with `scale-by-level`, its value will **increase proportionally with the item’s generated level**.

For example:
- An item with a base stat value and `scale-by-level: 1.0` will increase that stat by **+1 per level above 1**.
- This is handled internally by the stat system and does not require manual formulas.

This allows a single item definition to automatically grow in power across different level ranges.

## Use Cases
- Ensure that the same template provides weaker items at low levels and stronger ones at high levels.
- Restrict specific templates to early-game, mid-game, or endgame item pools.

## Examples
- `min: 1`, `max: 10` → early-game item
- `min: 40`, `max: 60` → mid- to late-game item

## Tips
- Leave both values blank to allow generation at any level.
- Use narrow level windows for specific tiered rewards.
- Pair this with `scale-by-level` in the **Stats** section to take full advantage of scaling.

Return to: [[Item Generator Module|module-item_generator]]
