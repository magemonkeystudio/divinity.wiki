# 🧬 Editor: Level

The **Level** option sets the minimum and/or maximum level range that the item can roll with when it’s generated. This is useful for progression control and stat scaling.

## How to Use
- Click the **Level** icon in the editor.
- You will be prompted to input:
  - **Minimum Level**
  - **Maximum Level**

These values define the range of levels this item can generate at.

## Impact on Stat Scaling

If the item includes stats that are configured to **scale with level**, the final stat values will increase accordingly when the item is rolled at a higher level.

For example, a stat defined like:
```
DAMAGE: "5 + 0.5 * LEVEL"
```
…would result in:
- Level 10 → 10 damage
- Level 40 → 25 damage

This makes the Level setting essential for dynamic item scaling.

## Use Cases
- Lock items to a certain stage of progression.
- Create versions of the same item for different level tiers.
- Let stat-based formulas scale items naturally.

## Examples
- `min: 1`, `max: 10` → early-game version
- `min: 40`, `max: 60` → late-game variant

## Tips
- Use narrow ranges for fixed-level drops (e.g., quest rewards).
- Use wide ranges if stat scaling is enabled and you want progression-based rolls.
- If left blank, the item can generate at any level.

Return to: [[Item Generator Module|module-item_generator]]
