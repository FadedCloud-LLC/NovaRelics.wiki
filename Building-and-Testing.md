# Building and Testing

## Build

Needs a JDK and Maven.

```bash
git clone https://github.com/FadedCloud-LLC/NovaRelics.git
cd NovaRelics
mvn -B package          # jar in target/
```

## Unit and integration tests

The tests are a separate Maven project in `testing/` (MockBukkit, JUnit, Mockito, ArchUnit), run against
the unchanged production classes.

```bash
mvn -B package -DskipTests
mvn -B -f testing/pom.xml verify                     # MockBukkit 1.21 (JDK 21)
mvn -B -f testing/pom.xml clean verify -Pmb-26.3     # MockBukkit 26.3 (JDK 25)
```

`verify` fails below 90 % line / 85 % branch coverage. Details:
[testing/README.md](https://github.com/FadedCloud-LLC/NovaRelics/blob/main/testing/README.md).

## Real-server tests

`testing/server-harness/` starts throwaway Paper and Spigot servers for every supported version and
plays scripted scenarios against them. It runs nightly in CI. See
[testing/server-harness/README.md](https://github.com/FadedCloud-LLC/NovaRelics/blob/main/testing/server-harness/README.md).

## Contributing

Open an issue or pull request on [GitHub](https://github.com/FadedCloud-LLC/NovaRelics). Bug fixes should
come with a regression test.
