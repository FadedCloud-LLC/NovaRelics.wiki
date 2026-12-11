# Rarities

Rarities are defined in `plugins/NovaRelics/rarities.yml`. A relic picks one with `rarity: <key>`.

```yaml
rarities:
  legendary:
    display-name: "Legendary"
    color: "<gradient:#FFAA00:#FFD700>"
    prefix: "<gradient:#FFAA00:#FFD700>[Legendary]</gradient>"
```

| Key | Used for |
|---|---|
| `display-name` | The rarity's name in `/nr info` and the GUI |
| `color` | MiniMessage colour tag for the rarity |
| `prefix` | Tag shown in front of the rarity |

`glow`, `aura-enabled`, `sound` and `particles` are in the default file but not applied yet; set `glow`
and `aura` on the relic itself.

The 7 defaults: **common**, **uncommon**, **rare**, **epic**, **legendary**, **mythic**, **divine**.
Add your own by adding a key, then run `/nr reload`.
