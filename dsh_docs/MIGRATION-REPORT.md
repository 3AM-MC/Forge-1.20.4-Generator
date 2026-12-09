# Migration Report

## Scope

This report documents the MCreator 2026.3 stable upgrade of the Forge 1.20.4
generator.

- Target plugin: `generator-forge-1.20.4`
- Plugin version: `2026.3-1.0.5.47-beta` (single source of truth: root `plugin.json`)
- Target MCreator: 2026.3.49611
- Supported MCreator range: `2026003` (all 2026.0.3 builds)
- Minecraft: 1.20.4
- Forge: 49.2.13
- Generated workspace: ForgeGradle 7.0.41, Gradle 9.9.3, Java 25 toolchain,
  Java 17 output
- Plugin build: Gradle 9.9.3, Java 25

The migration keeps one discoverable generator, `forge-1.20.4`. The private
`datapack-1.20.4` bundle contains templates, procedures, triggers, and utility
data only; it has no `generator.yaml` and is not exposed as a second generator.

## Baseline to Target

| Aspect | Baseline | Target |
| --- | --- | --- |
| Plugin metadata | `src/main/resources/plugin.json`, `2026.3-1.0.4.29-beta` | root `plugin.json`, `2026.3-1.0.5.47-beta`, `supportedversions: [2026003]` |
| MCreator API | 2026.3.48716 | 2026.3.49611 |
| Generated workspace Gradle | 9.9.2 | 9.9.3 (`distributionSha256Sum` pinned) |
| Generated workspace ForgeGradle | 7.0.40 | 7.0.41 |
| Plugin build Gradle | 9.9.2 | 9.9.3 |
| Repository selection | public first, mirrors appended | profile resolver (`auto`/`official`/`cn`/`ru`), see `src/main/docs/auto-source-switching.md` |
| Gradle user home | inherited from the host | `<workspace>/caches/gradle` when unset |

## Compatibility Decisions

Forge 1.20.4 uses SRG names at runtime, while ForgeGradle 7 develops against
official Mojang names. The generated workspace therefore applies
`net.minecraftforge.renamer` 1.1.2 to the jar task. The renamer writes its
reobfuscated output as `modid-1.0.jar`; the regular development jar is
`modid-1.0-dev.jar`. The renamer also generates the production Mixin refmap
from the single `modid.mixins.json` configuration.

ForgeGradle 6 rejects Gradle 9.x. The data standard requires Gradle 9.9.3 for
generated workspaces, so the workspace builds with ForgeGradle 7.0.41 instead
of ForgeGradle 6.0.54. Java 25 is the toolchain. Output is Java 17 bytecode
because Forge 49.2.13 runs on Java 17 and bundles Mixin 0.8.5, which has no
`JAVA_21` compatibility level. The data table's Java 21 output target is not
usable with this Forge/Mixin combination, so the workspace keeps
`options.release = 17` and this deviation is recorded here.

ForgeGradle 7.0.41 with Gradle 9.9.3 was validated locally: a probe project
declaring `id 'net.minecraftforge.gradle' version '7.0.41'` configured and ran
its tasks to `BUILD SUCCESSFUL` with the plugin resolved from
`maven.minecraftforge.net`. The ForgeGradle 7 banner reports that 1.20.4 and
earlier need the separate `net.minecraftforge.renamer` plugin, which the
workspace already applies.

## Repository Access

Workspace scripts select a repository profile before declaring repositories.
Resolution order: `-PmcreatorMavenMirror` / `-PnetworkProfile`,
`MCREATOR_MAVEN_MIRROR` / `MCREATOR_NETWORK_PROFILE`, then `auto`.

| Profile | Aliases | Behaviour |
| --- | --- | --- |
| `auto` | `mirrors` | Probe official endpoints, probe regional candidates, cache the result |
| `official` | `public` | Public repositories only |
| `cn` | `china` | China mirrors first, public fallbacks after |
| `ru` | `russia` | GitVerse / Google Central first, public fallbacks after |

An unrecognized value fails with `Unknown network profile "<value>"` and lists
the accepted values, so typos never degrade silently into a different network
policy. Probed results are cached for 30 minutes in
`<gradle-user-home>/caches/generator-forge-1.20.4/network-profile.properties`
(`profile` and `timestamp`), and forced profiles never write the cache.

Endpoint probes require HTTP 200-399, a non-empty body, and a body that does not
start with an HTML document. Official probe endpoints:

1. `maven.minecraftforge.net/net/minecraftforge/forge/maven-metadata.xml`
2. `maven.minecraftforge.net/net/minecraftforge/gradle/ForgeGradle/maven-metadata.xml`
3. `repo.maven.apache.org/maven2/org/slf4j/slf4j-api/maven-metadata.xml`
4. `plugins.gradle.org/m2/org/gradle/toolchains/foojay-resolver-convention/org.gradle.toolchains.foojay-resolver-convention.gradle.plugin/maven-metadata.xml`

`auto` uses the cache when it is fresh, picks `official` when every official
endpoint answers, otherwise compares regional candidate latency and picks the
fastest (locale breaks ties). When nothing answers it keeps `official` and
reports the source as `fallback`.

Generated workspaces keep the standard public repositories first. For plugin
management this means Gradle Plugin Portal and MinecraftForge; for dependency
resolution it means the ForgeGradle Mavenizer, `fg.forgeMaven`,
`fg.minecraftLibsMaven`, and Maven Central.

| Region | Repositories |
| --- | --- |
| China | Aliyun Gradle Plugin / Public, Tencent Cloud, Huawei Cloud, BMCLAPI |
| Russia | GitVerse, Google Central |

`allowInsecureContinueWhenDisabled` is enabled on every repository handler so a
public repository disabled by a connection error does not abort resolution
before the mirrors are tried. This keeps normal builds on the standard network
while allowing restricted networks to resolve plugins and dependencies.

## MCreator 2026.3 Items

| Item | Status | Notes |
| --- | --- | --- |
| Armor durability 0 | Implemented | `getDurabilityForType` uses `data.maxDamage`. |
| Synced-data entity layer conditions | Implemented | Synced data is available to layer/animation conditions. |
| Attribute-modifier enchantment component | N/A | Requires 1.21 enchantment data components. |
| Creative-tab hide title | N/A | The Forge 1.20.4 creative-tab builder has no hide-title operation. |
| Custom attack AI | Implemented | Forge goal/task adapters, including attack and target tasks. |
| Is-entity-moving procedure | Partial | Movement helpers exist; not every 2026.3 UI variant is exposed. |
| Item repair / empty / piglin / damage-source blocks | Implemented | Forge item/stack and damage-source procedure adapters. |
| Multipart block states | Implemented | Multipart-aware Java and JSON templates. |
| Synced animation conditions | Implemented | Animation conditions read synced entity data. |
| Shadow blocks | Partial | The generic block renderer supports normal block rendering. |
| Force redstone conduction | Implemented | Forge block-state conduction override. |
| Loot tables as loot modifiers | N/A | Requires the 1.21 loot-modifier serializer. |
| Void dimension | Implemented | Void dimension and noise-router JSON templates. |
| Enchantment weapon/armor effects | Partial | Custom enchantment classes generate; the 1.21 component system is unavailable. |
| Ordered enchantment value modifiers | N/A | Requires 1.21 ordered enchantment value modifiers. |
| Level-based enchantment inputs | N/A | Requires the 1.21 enchantment input API. |
| Raytrace water/fall reset modes | Partial | Basic raytrace support exists. |
| Strong power emission | Implemented | Strong/weak redstone emission handling. |
| Vector dot / cross product | Partial | Dot product is implemented; cross product is not a dedicated template. |
| Entity LOS / invulnerable / attack cooldown / force attack | Implemented | Forge combat/AI procedure adapters. |
| NeoForge dry-foliage support | N/A | NeoForge-only feature. |

## Destructive Changes

- The FG6 `reobfJar` task and manual Mixin annotation-processor arguments were
  removed. The Forge renamer plugin now owns reobfuscation and refmap
  generation.
- The separate `modid.mixins.refmap.json` configuration was removed. The jar
  manifest and run arguments now reference `modid.mixins.json`, which declares
  `modid.refmap.json`.
- The generated workspace archive is now `modid-1.0.jar`, matching
  `export_file`; the development jar is `modid-1.0-dev.jar`.
- The `types["base:*"]` template keys remain replaced by the 2026.3
  `types.base_blocks`, `types.base_blockentities`, `types.base_items`,
  `types.base_entities`, and `types.base_features` keys.
- Sign and hanging-sign blocks keep only user properties prefixed with
  `CUSTOM:`. Adding all vanilla properties produced 73,728 states and made
  `StateDefinition` construction pathological.
- `plugin.json` moved from `src/main/resources/` to the plugin root. The jar
  task includes it from the root so the archive keeps `plugin.json` at its top
  level, which is the location MCreator reads.
- Both workspace scripts now export `GRADLE_USER_HOME` to
  `<workspace>/caches/gradle` when the host does not define it. Builds that
  relied on an inherited Gradle home must pass `GRADLE_USER_HOME` explicitly.
- Root documentation was moved to `docs/`; migration records live in
  `dsh_docs/`.

## Known Limitations

- The data table's Java 21 output target cannot be used with Forge 49.2.13:
  its runtime is Java 17 and its bundled Mixin 0.8.5 has no `JAVA_21`
  compatibility level. The generator targets Java 17 bytecode instead.
- The Gradle wrapper distribution still uses the public `services.gradle.org`
  URL. Its SHA-256 digest is pinned, but the download itself is not mirrored.
- ForgeGradle 7's mavenizer runs during configuration and needs a Java 17
  installation it can discover through `GRADLE_USER_HOME/jdks`, `JAVA_HOME`, or
  `PATH`. When none is present it provisions one from Microsoft's CDN
  (`java_provisioner` / Disco), so a machine that has no Java 17 and no access
  to that CDN fails while configuring, before any repository is queried.
- Probe results depend on the network the workspace runs in. In the development
  sandbox Maven Central and the Gradle Plugin Portal group-metadata endpoint
  time out while the Aliyun, Tencent, Huawei, and BMCLAPI mirrors answer, so
  `auto` selects `cn` there. That is expected behaviour, not a built-in
  preference.
- Client rendering, GUI interaction, particles, models, and blockstate visuals
  require a real-machine client smoke test.
- Hanging-sign custom properties are limited to `CUSTOM:`; this is documented
  behavior to avoid an incompatible state explosion.
- The 1.21/NeoForge-only features listed as N/A above are not emulated with
  private reimplementations.
- The automated server test uses a deterministic vanilla block for its feature
  blockstate selector. This avoids a pathological test-fixture case where a
  random custom block with a false `canSurvive` procedure is placed and then
  removed by world generation.

## Validation Record

- The ForgeGradle 7.0.41 plugin resolves and configures under Gradle 9.9.3
  (`BUILD SUCCESSFUL`, JDK 25, `--no-daemon`).
- Workspace repository selection was exercised with the real
  `forge-1.20.4/workspacebase/settings.gradle` copied into a probe project:

  | Case | Result |
  | --- | --- |
  | `-PnetworkProfile=official` | `profile=official (forced)` |
  | `-PnetworkProfile=china` (alias) | `profile=cn (forced)` |
  | `MCREATOR_NETWORK_PROFILE=russia` | `profile=ru (forced)` |
  | `-PnetworkProfile=bogus` | fails with the accepted-value message |
  | `auto`, first run | probes, then `profile=cn (probed)` |
  | `auto`, second run | cache hit, `profile=cn (cached)` |
  | cache file | `profile=cn`, `timestamp` present |

- Endpoint timings recorded during that run: Forge metadata 200/2469 ms,
  ForgeGradle metadata 200/1167 ms, Maven Central `SocketTimeoutException`,
  Plugin Portal group metadata timeout, Plugin Portal marker metadata 206/3047 ms,
  Aliyun 206/123 ms, Tencent 206/356 ms, Huawei 206/64 ms, BMCLAPI 200/893 ms,
  GitVerse timeout, Google Central 206/632 ms.
- The generated workspace configuration is migrated to ForgeGradle 7 and the
  renamer pipeline. A full workspace build and dedicated-server startup remain
  for real-machine validation on a normal Windows file system. The dependency
  resolution probe of the full Forge classpath reached the mavenizer and then
  failed with `Failed to find JDK for version 17` because the sandbox has no
  Java 17 and blocks the Disco download
  (`microsoft-jdk-17.0.21.1-windows-x64.zip`); the probe therefore never
  reported the resolved repository list.
- The integration suite covers workspace setup, texture references, base and
  resource generation, all 41 registered mod element types, pack maker tools,
  procedure blocks, JSON triggers, command arguments, features, enchantments,
  AI tasks, base regeneration, JSON verification, and the Gradle code provider.
- The archive name and Mixin configuration changes are reflected in the
  generator resources and exported plugin archive.
