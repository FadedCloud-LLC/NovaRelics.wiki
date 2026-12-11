# Commands and Permissions

Main command: `/novarelics`, aliases `/nr` and `/relics`. Using it needs `novarelics.use` (default: everyone).

| Command | Description | Permission |
|---|---|---|
| `/nr help` | Show help | — |
| `/nr list` | List all relics | — |
| `/nr info <id>` | Show a relic's details | — |
| `/nr give <player> <id> [amount]` | Give a relic | `novarelics.give` |
| `/nr take <player> <id>` | Remove a relic from a player | `novarelics.take` |
| `/nr editor [id]` | Open the in-game relic editor | `novarelics.editor` |
| `/nr create <id>` | Create a blank relic file | `novarelics.create` |
| `/nr delete <id>` | Delete a relic file | `novarelics.delete` |
| `/nr import <file>` | Import a relic YAML file | `novarelics.import` |
| `/nr export <id>` | Export a relic to YAML | `novarelics.export` |
| `/nr reload` | Reload configs, rarities, languages and relics | `novarelics.reload` |

Tab completion only suggests sub-commands, players and relic ids you have permission to use.

## Permission nodes

| Node | Default | Grants |
|---|---|---|
| `novarelics.use` | everyone | The base command |
| `novarelics.admin` | op | All the nodes below |
| `novarelics.reload` | op | `/nr reload` |
| `novarelics.give` | op | `/nr give` |
| `novarelics.take` | op | `/nr take` |
| `novarelics.editor` | op | `/nr editor` |
| `novarelics.create` | op | `/nr create` |
| `novarelics.delete` | op | `/nr delete` |
| `novarelics.import` | op | `/nr import` |
| `novarelics.export` | op | `/nr export` |

A relic can also require its own permission to be used: set `permission:` in the relic file (see [[Relic Files]]).

## In-game editor

`/nr editor` opens a GUI listing every relic; `/nr editor <id>` opens one relic. You can change the
name, material, rarity, lore and other fields. Text fields are typed in chat when the editor asks for them.
