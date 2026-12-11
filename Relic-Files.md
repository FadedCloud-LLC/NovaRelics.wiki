# Relic Files

Each relic is one YAML file in `plugins/NovaRelics/relics/`. The file name doesn't matter; the `id` does.
Text fields use [MiniMessage](https://docs.advntr.dev/minimessage/format.html) (`<gradient:#AA55FF:#55FFFF>`,
`<gray>`, `<bold>`…).

A file with a YAML syntax error is reported in the console and skipped.

## Full example

```yaml
id: storm_caller                       # unique id, used in commands
display-name: "<gradient:#FFAA00:#FFD700>Storm Caller</gradient>"
material: BLAZE_ROD
rarity: legendary                      # a key from rarities.yml
category: weapon                       # free text, for your own grouping
permission: ""                         # if set, players need it to use the relic
custom-model-data: 0                   # for resource packs (0 = none)
glow: true                             # enchantment glint

lore:
  - ""
  - "<gray>Right-click to call down a storm."

item-flags:
  - HIDE_ATTRIBUTES

enchantments:
  sharpness: 3                         # vanilla or namespaced keys; legacy Bukkit names also work

aura:                                  # see the Auras page
  enabled: true
  type: LIGHTNING_EFFECT
  particle: ELECTRIC_SPARK
  only-when-held: true

triggers:                              # see the Triggers page
  RIGHT_CLICK:                         # each trigger runs its abilities in order
    - type: LIGHTNING                  # see the Abilities page
      target: CURSOR
      radius: 4
    - type: SHOCKWAVE
      radius: 6
      damage: 4.0

cooldown:
  type: PER_PLAYER                     # PER_PLAYER, GLOBAL or SHARED
  duration: 45                         # seconds
  shared-key: ""                       # SHARED only: relics with the same key share one cooldown

recipes: []                            # see the Recipes page
```

## Item appearance

| Key | Description |
|---|---|
| `material` | Any Bukkit material name |
| `custom-model-data` | Custom model data for resource packs |
| `skull-texture` | For `PLAYER_HEAD`: a Base64 texture value or a `http(s)://textures.minecraft.net/...` URL |
| `head-database-id` | Use a head from HeadDatabase |
| `itemsadder-id` | Use an ItemsAdder item as the base (`namespace:id`) |
| `oraxen-id` | Use an Oraxen item as the base |
| `nexo-id` | Use a Nexo item as the base |

The item-plugin keys need that plugin installed; see [[Integrations]].

## Cooldowns

| `type` | Meaning |
|---|---|
| `PER_PLAYER` | Each player has their own cooldown (default) |
| `GLOBAL` | One cooldown for the whole server |
| `SHARED` | Relics with the same `shared-key` share one cooldown per player |

`duration: 0` means no cooldown. The "on cooldown" message is sent at most once every 2 seconds per
relic. Cooldowns are kept in memory or in the database (`cooldown.storage` in [[Configuration]]).

## Not implemented yet

`max-charges` is read but has no effect yet.
