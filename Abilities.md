# Abilities

An ability is one action a relic performs when its [[Triggers|trigger]] fires. Each entry under a trigger
has a `type` plus that ability's options. Options you leave out use the default shown.

```yaml
triggers:
  RIGHT_CLICK:
    - type: POTION_EFFECT
      effect: SPEED
      duration: 200      # ticks
      amplifier: 1
    - type: SOUND
      sound: ENTITY_PLAYER_LEVELUP
```

Abilities run in order. If one fails (for example `TAKE_MONEY` when the player can't pay), the rest of
that trigger's list doesn't run. Money abilities need Vault and an economy plugin.

## All 50 abilities

| Type | What it does | Options (default) |
|---|---|---|
| `ACTIONBAR` | Shows a message in the player's action bar. | `message`="" |
| `AUTO_REPLANT` | Automatically replants crops after harvesting. | `replant-delay-ticks`=1 |
| `AUTO_SMELT` | Automatically smelts block drops when broken. | — |
| `BOOST_DAMAGE` | Multiplies or adds to the player's outgoing damage. | `amount`=0.0, `multiplier`=1.5 |
| `BROADCAST` | Broadcasts a MiniMessage-formatted message to all online players. | `message`="" |
| `CHARGE` | Dashes the player forward in the direction they are looking. | `power`=2.0, `vertical`=0.2 |
| `COMMAND` | Executes one or more commands as console or player. | `commands` (string or list; `%player%`, `%relic%`, `%world%` are replaced), `executor`=`CONSOLE` or `PLAYER`, `delay`=0 (ticks) |
| `CONSUME_RELIC` | Removes one or more of this relic from the player's inventory. | `amount`=1 |
| `COOLDOWN_REDUCTION` | Reduces the cooldown of another relic by a percentage. | `reduction`=50.0, `target-relic`="" |
| `CURE` | Removes negative (or all) potion effects from the player. | `negative-only`=true |
| `CUSTOM_RECIPE_UNLOCK` | Unlocks a custom recipe for the player. | `recipe-id`="" |
| `DOUBLE_DROPS` | Doubles block drops when the relic is held. | `requires-silk-touch`=false |
| `EXPLOSION` | Creates an explosion at the player or cursor location. | `break-blocks`=false, `fire`=false, `power`=2.0, `target`="PLAYER" |
| `FEED` | Restores the player's hunger and saturation. | `hunger`=20, `saturation`=5.0 |
| `FIREBALL` | Launches a fireball in the player's facing direction. | `fire`=true, `yield`=1.0 |
| `FIREWORK` | Launches a configurable firework at the player's location. | `color`="#FF0000", `effect`="BALL_LARGE", `fade-color`="#FFFFFF", `flicker`=true, `power`=1, `trail`=false |
| `FLIGHT` | Grants the player temporary creative flight. | `duration`=10 |
| `FULL_REPAIR` | Fully repairs a damaged item when used in an anvil. | `xp-cost`=1 (minimum 1 in survival), `money-cost`=0.0, `allowed-items`=[] (empty = any damageable item) |
| `GAIN_HEALTH_ON_KILL` | Heals the player when they kill a mob. | `amount`=4.0, `max-health-cap`=true, `percent`=false |
| `GIVE_ITEM` | Gives the player a specified item, dropping overflow naturally. | `amount`=1, `material`="STONE" |
| `GIVE_MONEY` | Gives the player Vault currency. | `amount`=100.0 |
| `GIVE_XP` | Grants experience points or levels to the player. | `amount`=10, `levels`=false |
| `GLOW` | Makes nearby entities glow (visible through walls) temporarily. | `duration`=5, `include-player`=false, `radius`=10.0 |
| `HEAL` | Heals the player by a flat or percentage amount. | `amount`=4.0, `percent`=false |
| `INVINCIBILITY` | Grants the player temporary invincibility frames. | `duration`=60 |
| `KEEP_ITEM` | Keeps the relic in the player's inventory on death. | — |
| `KNOCKBACK` | Knocks back all nearby entities away from the player. | `include-player`=false, `power`=2.0, `radius`=5.0, `vertical`=0.4 |
| `LAUNCH` | Launches the player upward and optionally forward. | `horizontal`=0.0, `vertical`=1.5 |
| `LIGHTNING` | Strikes lightning at the target location. | `damage`=true, `radius`=0, `target`="CURSOR" |
| `LOOK_TELEPORT` | Teleports the player to the top of the block they are looking at. | `distance`=30 |
| `MESSAGE` | Sends a MiniMessage-formatted chat message to the player. | `message`="" |
| `NEARBY_HEAL` | Heals all nearby players within a radius. | `amount`=4.0, `include-self`=true, `radius`=8.0 |
| `PARTICLE` | Spawns a configurable particle effect at the player. | `count`=10, `offset-x`=0.3, `offset-y`=0.5, `offset-z`=0.3, `particle`="ENCHANT", `speed`=0.1 |
| `PHANTOM_STRIKE` | Teleports the player behind the entity they are looking at. | `distance`=20, `offset`=1.5 |
| `POTION_EFFECT` | Applies a potion effect to the player. | `ambient`=true, `amplifier`=0, `duration`=200, `effect`="SPEED", `particles`=true |
| `PREVENT_DEATH` | Prevents the player from dying with a configurable chance. | `chance`=100.0, `heal-to`=4.0 |
| `PULL` | Pulls nearby entities toward the player. | `include-player`=false, `power`=2.0, `radius`=8.0, `vertical`=0.2 |
| `REDUCE_DAMAGE` | Reduces incoming damage by a multiplier or flat amount. | `amount`=0.0, `multiplier`=0.5 |
| `REPAIR_PERCENT` | Repairs the held item by a configurable percentage. | `percent`=25.0 |
| `SET_ON_FIRE` | Sets nearby entities on fire. | `duration`=5, `include-player`=false, `radius`=5.0 |
| `SHOCKWAVE` | Deals damage and knocks back all nearby entities. | `damage`=4.0, `knockback-power`=1.5, `knockback`=true, `radius`=6.0 |
| `SOUND` | Plays a sound at the player's location. | `pitch`=1.0, `sound`="ENTITY_EXPERIENCE_ORB_PICKUP", `volume`=1.0 |
| `SPAWN_ENTITY` | Spawns one or more entities at the player's location. | `count`=1, `type`="ZOMBIE" |
| `STEAL_HEALTH` | Drains health from the nearest entity and gives it to the player. | `amount`=4.0, `radius`=5.0 |
| `TAKE_MONEY` | Withdraws Vault currency from the player. | `amount`=100.0 |
| `TELEPORT` | Teleports the player to a random or configured location. | `mode`=`RANDOM`, `COORDINATES` or `BED_SPAWN`; `radius`=50, `min-radius`=5, `safe`=true (RANDOM); `x`, `y`, `z` (COORDINATES) |
| `TITLE` | Displays a title and subtitle to the player. | `fade-in`=10, `fade-out`=20, `stay`=70, `subtitle`="", `title`="" |
| `TREE_FELLER` | Fells an entire tree when a log is broken. | `max-blocks` (default: `performance.max-tree-feller-blocks`, 128) |
| `VEIN_MINE` | Mines all connected blocks of the same type. | `max-blocks` (default: `performance.max-vein-mine-blocks`, 64) |
| `WEB_TRAP` | Places cobwebs at nearby entities' feet, removed after a duration. | `duration`=3, `include-player`=false, `radius`=4.0 |

Durations are in **seconds** for `FLIGHT`, `GLOW`, `SET_ON_FIRE` and `WEB_TRAP`, and in
**ticks** (20 = 1 s) for `INVINCIBILITY`, `POTION_EFFECT`, `TITLE` fades and `COMMAND`'s `delay`.

`EXPLOSION` is attributed to the player, so protection plugins check that player's build rights when
`break-blocks: true`.
