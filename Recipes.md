# Recipes

Relics can be crafted. Add a `recipes:` list to the relic file; each entry registers one recipe that
makes the relic. Set `recipes.enabled: false` in [[Configuration]] to turn them all off.

```yaml
recipes:
  - type: SHAPED
    amount: 1
    shape:
      - " D "
      - "DSD"
      - " D "
    ingredients:
      D: DIAMOND
      S: NETHER_STAR

  - type: SHAPELESS
    ingredients:
      - EMERALD
      - GOLD_INGOT
      - FEATHER

  - type: FURNACE
    input: AMETHYST_SHARD
    experience: 0.5
    cook-time: 200          # ticks
```

| Type | Keys |
|---|---|
| `SHAPED` | `shape` (up to 3 rows), `ingredients` (character → material) |
| `SHAPELESS` | `ingredients` (list of materials) |
| `FURNACE` | `input`, `experience`, `cook-time` |

All types accept `amount`. Other recipe types are not registered yet. The `CUSTOM_RECIPE_UNLOCK`
ability adds a recipe to a player's recipe book.
