# Migration Report

## Scope

This report documents the MCreator 2026.3 stable upgrade of the Forge 1.20.4
generator.

- Target plugin: `generator-forge-1.20.4`
- Plugin version: `2026.3-1.0.4.29-beta`
- Target MCreator: 2026.3.48716
- Supported MCreator range: `202600348716` through `202600399999`
- Minecraft: 1.20.4
- Forge: 49.2.13
- Generated workspace: ForgeGradle 7.0.40, Gradle 9.9.2, Java 25 toolchain,
  Java 17 output
- Plugin build: Gradle 9.9.2, Java 25

The migration keeps one discoverable generator, `forge-1.20.4`. The private
`datapack-1.20.4` bundle contains templates, procedures, triggers, and utility
data only; it has no `generator.yaml` and is not exposed as a second generator.

## Compatibility Decisions

Forge 1.20.4 uses SRG names at runtime, while ForgeGradle 7 develops against
official Mojang names. The generated workspace therefore applies
`net.minecraftforge.renamer` 1.1.2 to the jar task. The renamer writes its
reobfuscated output as `modid-1.0.jar`; the regular development jar is
`modid-1.0-dev.jar`. The renamer also generates the production Mixin refmap
from the single `modid.mixins.json` configuration.

ForgeGradle 6 rejects Gradle 9.x. The data standard requires Gradle 9.9.2 for
generated workspaces, so the workspace builds with ForgeGradle 7.0.40
instead of ForgeGradle 6.0.54. Java 25 is the toolchain. Output is Java 17
bytecode because Forge 49.2.13 runs on Java 17 and bundles Mixin 0.8.5,
which has no `JAVA_21` compatibility level. The data table's Java 21 output
target is not usable with this Forge/Mixin combination.

## Repository Access

Generated workspaces keep the standard public repositories first. For plugin
management this means Gradle Plugin Portal and MinecraftForge; for dependency
resolution it means the ForgeGradle Mavenizer, `fg.forgeMaven`,
`fg.minecraftLibsMaven`, and Maven Central.

Fallback repositories are appended after the public entries:

| Region | Repositories |
| --- | --- |
| China | Aliyun Gradle Plugin / Public, Tencent Cloud, Huawei Cloud, BMCLAPI |
| Russia | GitVerse Maven Central mirror |

Gradle queries these mirrors only when the preceding public repository cannot
serve the artifact. `allowInsecureContinueWhenDisabled` is enabled on the
repository handler so a public repository disabled by a connection error does
not abort resolution before the mirrors are tried. This keeps normal builds on
the standard network while allowing restricted networks to resolve plugins and
dependencies.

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
- Root documentation was moved to `docs/`; the repository root keeps only
  `LICENSE` and `CHANGELOG.md`.

## Known Limitations

- The data table's Java 21 output target cannot be used with Forge 49.2.13:
  its runtime is Java 17 and its bundled Mixin 0.8.5 has no `JAVA_21`
  compatibility level. The generator targets Java 17 bytecode instead.
- Repository fallbacks cover plugin and dependency resolution. The Gradle
  wrapper distribution still uses the public `services.gradle.org` URL, and
  mirror reachability from restricted networks was not verified here.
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

- The plugin archive builds with Gradle 9.9.2 and JDK 25.
- The generated workspace configuration is migrated to ForgeGradle 7 and the
  renamer pipeline. A full workspace build and dedicated-server startup remain
  for real-machine validation on a normal Windows file system.
- The integration suite covers workspace setup, texture references, base and
  resource generation, all 41 registered mod element types, pack maker tools,
  procedure blocks, JSON triggers, command arguments, features, enchantments,
  AI tasks, base regeneration, JSON verification, and the Gradle code provider.
- The archive name and Mixin configuration changes are reflected in the
  generator resources and exported plugin archive.

