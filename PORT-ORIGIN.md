# Fabric 26.3 port provenance

This source-preparation archive is based on the exact third-party Fabric release
[v26.3.0-port.1](https://github.com/OctoMiku01/illager-invasion/releases/tag/v26.3.0-port.1)
at commit `bdfa0a6b1a72b5c91b53e86e2389c2eb0eaf3334` (not the later moving branch).
Original release source: <https://codeload.github.com/OctoMiku01/illager-invasion/tar.gz/refs/tags/v26.3.0-port.1>.
Retrieved source archive SHA-256: `30c9625b6d127ff1a156923551b00991305556b7b605c91756fb4477245cf9a3`.
Original release Fabric JAR SHA-256: `7dab0ad0dbd8d2da7c9741688bc7e9d773ba38a908265d92e7a8c0b582cbfb5f`.

The port originates in [Fuzss/illager-invasion](https://github.com/Fuzss/illager-invasion);
the original Fabric 26.2.0 release is
[v26.2.0-mc26.2/fabric](https://github.com/Fuzss/illager-invasion/releases/tag/v26.2.0-mc26.2%2Ffabric)
(short commit `21d46d6`). Upstream authors Dricky, Safro, Zeckemith and Fuzs,
and port author OctoMiku01, retain their attribution. Both upstream code and
assets are MIT-licensed. The byte-identical notices in LICENSE.md and
LICENSE-ASSETS.md are restored from the upstream repository's main branch
(blob `2913e841c889eca230976059441809086b40aae9` for both):
<https://github.com/Fuzss/illager-invasion/blob/main/LICENSE.md> and
<https://github.com/Fuzss/illager-invasion/blob/main/LICENSE-ASSETS.md>.

Local changes: two calls to the 26.3 method `BlockPos.withinBoxByManhattanDistance`
restore the original 26.2 box-shaped scan ordered by Manhattan distance in
Lost Candle and the Sorcerer's magic-fire placement. New radius-only
`withinManhattan` clipped old corner positions; no other gameplay changes.
No encounter, loot, template, registry, placement, configuration, or VWC
resource changes. A minimal Fabric-only Java 25 GitHub Actions workflow is
provided for a prospective branch named `26.3`; it is not run or published
here. Existing wrapper and build model are retained.

## Local verification
- Compared the prepared tree against the exact release-tag archive. Only two
  Java lines differ, and the added files are this provenance note, the two
  upstream MIT notices and one build workflow. All original resources are
  byte-identical.
- Both modified Java classes compile with Java 25 against the exact official
  Minecraft 26.3 server/client JARs, original port 26.3.0-port.1 JAR, Fabric API,
  Puzzles Lib 26.3.19, Forge Config API Port 26.3.1 and embedded
  Multiloader Data Extensions 26.3.1.
- Direct invocation of the native 26.3 BlockPos iterators returns 833→4913
  positions for radius 8 and 7→27 for radius 1, all unique and nondecreasing
  by Manhattan distance. No world generation or gameplay simulation was run.
- A full wrapper build was attempted with Java 25, restricted to Common and
  Fabric; the wrapper could not fetch Gradle 9.5.1 due to an unavailable
  network route. There is no newly built installable JAR from this preparation.
  No GitHub Actions run was started.
