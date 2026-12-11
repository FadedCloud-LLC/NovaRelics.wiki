# Installation

## Requirements

| Minecraft | Server | Java |
|---|---|---|
| 1.20 – 1.20.4 | Spigot or Paper | 17 |
| 1.20.5 – 1.21.11 | Spigot or Paper | 21 |
| 26.x (up to 26.3) | Spigot or Paper | 25 |

Every Paper release from 1.20 to 26.3 and Spigot 1.20.1, 1.20.6, 1.21.11 and 26.3 are tested on real
servers by the harness in `testing/server-harness/` (25 of 25 pass). See
[REAL_SERVER_TEST_RESULTS.md](https://github.com/FadedCloud-LLC/NovaRelics/blob/main/docs/audit/REAL_SERVER_TEST_RESULTS.md).

> **Note:** Spigot support and the 1.20 – 26.3 range are on `main` and ship in the next release. The current
> release, 1.0.1, runs only on Paper 1.18.2, 1.19.4, 1.20.6, 1.21.11 and 26.1.2. To use the new version now,
> build it from source (see [[Building and Testing]]).

All plugin integrations are optional; see [[Integrations]].

## Installing

1. Download the jar from the [latest release](https://github.com/FadedCloud-LLC/NovaRelics/releases/latest).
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

## SQLite driver

The jar doesn't bundle a SQLite driver: Spigot and Paper ship one, and NovaRelics uses it. MySQL is
supported too; see [[Configuration]].
