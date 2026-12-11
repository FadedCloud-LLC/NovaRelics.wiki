<p align="center">
  <img src="https://raw.githubusercontent.com/FadedCloud-LLC/NovaRelics/main/docs/assets/icon.png" width="160" alt="NovaRelics icon">
</p>

# NovaRelics

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-db61a2?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/APonder-Dev)

NovaRelics is a custom relic and survival item framework for **Spigot and Paper 1.20 – 26.4**. You build
relics, charms, consumables and magical equipment in YAML: pick an item, give it triggers, and attach
abilities, auras, cooldowns and recipes. No Java required.

## Pages

| Page | What it covers |
|---|---|
| [[Installation]] | Requirements, installing, updating |
| [[Commands and Permissions]] | Every `/nr` sub-command and permission node |
| [[Relic Files]] | The full relic YAML format, item options, cooldowns |
| [[Triggers]] | The 28 events that can fire a relic |
| [[Abilities]] | The 50 built-in abilities and their options |
| [[Auras]] | Particle auras and their settings |
| [[Rarities]] | `rarities.yml` and the 7 default rarities |
| [[Recipes]] | Shaped, shapeless and furnace recipes for relics |
| [[Configuration]] | `config.yml`, storage and language files |
| [[Placeholders]] | PlaceholderAPI placeholders |
| [[Integrations]] | Vault, PlaceholderAPI, ItemsAdder, Oraxen, Nexo, HeadDatabase |
| [[Building and Testing]] | Building from source and running the test suites |

## Quick start

1. Drop `NovaRelics-<version>.jar` in `plugins/` and restart.
2. Look at the 15 bundled relics in `plugins/NovaRelics/relics/`.
3. Copy one, change its `id`, and run `/nr reload`.
4. `/nr give <player> <id>`.

## Support the project

NovaRelics is built and maintained by [APonder.dev](https://github.com/APonder-Dev). If it helps your
server, you can support its development on **[GitHub Sponsors](https://github.com/sponsors/APonder-Dev)**.
