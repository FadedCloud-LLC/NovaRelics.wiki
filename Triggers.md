# Triggers

A trigger is the event that runs a relic's abilities. List triggers under `triggers:` in the relic file;
each holds a list of [[Abilities]] that run in order.

```yaml
triggers:
  KILL_MOB:
    - type: GAIN_HEALTH_ON_KILL
      amount: 4.0
  PLAYER_DEATH:
    - type: PREVENT_DEATH
      chance: 100
      heal-to: 6.0
    - type: CONSUME_RELIC
```

Passive triggers (movement, combat, death, join…) look at the relic in the **main hand, off hand and
armour slots**. Each relic runs at most once per event, even if the player carries several copies.

| Trigger | Fires when |
|---|---|
| `RIGHT_CLICK` | Right-click with the relic in hand |
| `LEFT_CLICK` | Left-click with the relic in hand |
| `SHIFT_RIGHT_CLICK` | Sneak + right-click |
| `SHIFT_LEFT_CLICK` | Sneak + left-click |
| `ANVIL` | The relic is combined with another item in an anvil (e.g. Mending Wool) |
| `SMITHING_TABLE` | The relic is used in a smithing table |
| `GRINDSTONE` | The relic is used in a grindstone |
| `CONSUME` | The relic is eaten or drunk |
| `BREAK_BLOCK` | The player breaks a block while holding the relic |
| `PLACE_BLOCK` | The player places a block |
| `KILL_MOB` | The player kills a mob |
| `KILL_PLAYER` | The player kills another player |
| `ENTITY_DAMAGE` | The player damages an entity |
| `ENTITY_DAMAGED` | The player takes damage |
| `PLAYER_DEATH` | The player dies (use with `PREVENT_DEATH`, `KEEP_ITEM`) |
| `PLAYER_RESPAWN` | The player respawns |
| `PROJECTILE_HIT` | A projectile shot by the player hits |
| `MOVE` | The player moves to a new block |
| `JUMP` | The player jumps |
| `SNEAK` | The player starts sneaking |
| `FISH` | The player catches a fish |
| `EQUIP` | The relic is put in the main hand or an armour slot |
| `UNEQUIP` | The relic leaves the main hand or an armour slot |
| `JOIN` | The player joins |
| `QUIT` | The player quits |
| `WORLD_CHANGE` | The player changes world |
| `COMMAND` | The player runs a command matching `command-pattern` (set on each ability) |
| `CUSTOM_EVENT` | Reserved for other plugins; NovaRelics itself never fires it |

## COMMAND example

```yaml
triggers:
  COMMAND:
    - type: HEAL
      command-pattern: "/spawn"     # matches "/spawn" and "/spawn anything"
      amount: 20
```
