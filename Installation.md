# Installation

## Requirements

| Minecraft | Server | Java |
|---|---|---|
| 1.20 – 1.20.4 | Spigot or Paper | 17 |
| 1.20.5 – 1.21.11 | Spigot or Paper | 21 |
| 26.x (up to 26.4) | Spigot or Paper | 25 |

Every Paper release from 1.20 to 26.4 and Spigot 1.20.1, 1.20.6, 1.21.11, 26.3 and 26.4 are tested on real
servers by the harness in `testing/server-harness/` (27 of 27 pass). Paper 26.4 was tested on an alpha build, because Paper has no stable 26.4 build yet. See
[REAL_SERVER_TEST_RESULTS.md](https://github.com/FadedCloud-LLC/NovaRelics/blob/main/docs/audit/REAL_SERVER_TEST_RESULTS.md).

All plugin integrations are optional; see [[Integrations]].

## Installing

1. Download `NovaRelics-1.1.1.jar` from the [latest release](https://github.com/FadedCloud-LLC/NovaRelics/releases/latest).
2. Put it in `plugins/`.
3. Restart the server (don't use `/reload`).

The first start creates:

```
plugins/NovaRelics/
├── config.yml        # see Configuration
├── rarities.yml      # see Rarities
├── language/         # en.yml, es.yml, ru.yml
├── relics/           # one YAML file per relic (15 bundled)
└── data.db           # SQLite player data (default storage)
```

## Updating

Stop the server, replace the jar, start it again. Your relic files and configs are kept. Config keys
that were removed in later versions are ignored, so old configs keep working.

From 1.0.x to 1.1.0, note that `/nr export` now writes to `plugins/NovaRelics/exports/`, and Vein Mine and
Tree Feller follow vanilla drop rules and use tool durability. See the
[changelog](https://github.com/FadedCloud-LLC/NovaRelics/blob/main/CHANGELOG.md).

## SQLite driver

The jar doesn't bundle a SQLite driver: Spigot and Paper ship one, and NovaRelics uses it. MySQL is
supported too; see [[Configuration]].
