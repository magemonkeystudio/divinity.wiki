Main file: `plugins/Divinity/worth.yml`

Worth is the base value used by economy-facing features. `worth.yml` owns the number; the Sell module owns the selling GUI and flow.

## Files and relationships

- `worth.yml` — material/item value rules.
- `modules/sell/settings.yml` — selling GUI.
- `modules/drops/` and `modules/loot/` — reward sources that can feed the economy.
- Items can also expose `SALE_PRICE` through their stats.

The bundled default is intentionally empty:

<details>
<summary><code>worth.yml</code> — bundled default</summary>

```yaml
worth-calculator: {}
```

</details>

Start with common drops and custom items, then test the Sell GUI. If a module applies a multiplier, adjust the base value before changing the multiplier.

See [10 — Modules](10-Modules.md) → [Sell](modules/20-sell.md).
