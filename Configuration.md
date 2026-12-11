# Configuration

`plugins/NovaRelics/config.yml`. Apply changes with `/nr reload` (storage changes need a restart).

```yaml
storage:
  type: SQLITE        # SQLITE or MYSQL
  mysql:
    host: localhost
    port: 3306
    database: novarelics
    username: root
    password: password
    pool-size: 10
    connection-timeout: 30000
    idle-timeout: 600000
    max-lifetime: 1800000
    use-ssl: false                     # turn on whenever MySQL is not on localhost
    allow-public-key-retrieval: true

aura:
  enabled: true
  render-distance: 32                  # blocks
  global-update-ticks: 4
  chunk-aware: true

cooldown:
  storage: MEMORY                      # MEMORY or DATABASE
  notify-on-cooldown: true

recipes:
  enabled: true

performance:
  aura-disabled-worlds: []
  max-vein-mine-blocks: 64
  max-tree-feller-blocks: 128

debug: false
language: en                           # en, es or ru
```

## Storage

- **SQLite** (default): `plugins/NovaRelics/data.db`, using the driver that ships with Spigot and Paper.
- **MySQL**: pooled with HikariCP. If the connection or table creation fails, NovaRelics falls back to
  SQLite and logs why.

## Languages

Message files are in `plugins/NovaRelics/language/`: `en.yml`, `es.yml`, `ru.yml`. Pick one with
`language:`. To add a language, copy `en.yml` to `<code>.yml`, translate the values, and set
`language: <code>`.

## Metrics

NovaRelics sends anonymous usage statistics to [bStats](https://bstats.org/plugin/bukkit/NovaRelics/32075).
Turn this off for all plugins in `plugins/bStats/config.yml`.
