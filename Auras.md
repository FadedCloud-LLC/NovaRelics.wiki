# Auras

An aura is a particle effect drawn around a player who holds or wears a relic.

```yaml
aura:
  enabled: true
  type: DOUBLE_SPIRAL_EFFECT
  particle: DUST_COLOR_TRANSITION
  from-color: "#AA55FF"
  to-color: "#55FFFF"
  size: 1.0
  radius: 1.2
  speed: 0.06
  amount: 12
  update-ticks: 5
  only-when-held: true
```

| Key | Description |
|---|---|
| `type` | The aura style (below) |
| `particle` | Any Bukkit particle name |
| `color` | Hex colour for `DUST` |
| `from-color` / `to-color` | Hex colours for `DUST_COLOR_TRANSITION` |
| `size` | Dust particle size |
| `radius` | Radius of the shape in blocks |
| `speed`, `amount`, `offset-x/y/z` | Particle speed, count and spread |
| `update-ticks` | Server ticks between frames |
| `only-when-held` | `true`: only in the main or off hand. `false`: also when worn |

Colours outside `000000`–`FFFFFF` fall back to white.

## Styles

| `type` | Style |
|---|---|
| `SPIRAL_EFFECT` | One rising spiral |
| `DOUBLE_SPIRAL_EFFECT` | Two intertwined spirals |
| `CIRCLE_EFFECT` | A ring around the player |
| `GROUND_RING` | A ring at the player's feet |
| `PULSE_EFFECT` | An expanding pulse |
| `MAGIC_EFFECT` | Magic sparkles |
| `FIRE_EFFECT` | Flames |
| `ICE_EFFECT` | Frost |
| `NATURE_EFFECT` | Nature particles |
| `SHADOW_EFFECT` | Dark smoke |
| `LIGHTNING_EFFECT` | Electric sparks |
| `CELESTIAL_EFFECT` | Stars |
| `VOID_EFFECT` | Void particles |
| `TOTEM_EFFECT` | Totem particles |

Other names (`CUSTOM`, `CUSTOM_PARTICLE_AURA`, `TRAIL_EFFECT`, `BEACON_EFFECT`, …) are accepted and drawn
as a circle with your `particle`. An unknown name is treated as `CUSTOM_PARTICLE_AURA`.

## Performance

Global settings are under `aura:` in [[Configuration]]: `render-distance` (only nearby players see
auras), `chunk-aware`, and `performance.aura-disabled-worlds`. Each style caps its own particles per
frame (8–30).
