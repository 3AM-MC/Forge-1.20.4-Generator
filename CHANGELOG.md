# Changelog

Version format: `{mcreator_version}-MAJOR.MINOR.PATCH.REVISION[-TYPE]`. The patch number is incremented once per dialogue round and the revision is incremented for every changed source file.

## 2026.3-1.0.4.29-beta

### Changes
- Generated workspaces keep the public Gradle Plugin Portal, MinecraftForge, and Maven Central repositories as the default resolution order.
- Plugin and dependency resolution now fall back to Aliyun, Tencent Cloud, Huawei Cloud, BMCLAPI, and GitVerse mirrors when public repositories fail or time out.
- The fallback list covers both the settings plugin-management repositories and the project dependency repositories.

## 2026.3-1.0.3.23-beta

### Changes
- Generated workspaces now target Java 17 bytecode, matching the Java 17 runtime and Mixin 0.8.5 bundled with Forge 49.2.13.
- The reobfuscated export jar is `modid-1.0.jar`; the development jar is `modid-1.0-dev.jar`.
- Existing workspaces can export their `reobfJar` output again after the plugin update.

### Fixes
Fixed 2 bug(s).
- The generated Mixin configuration used a compatibility level newer than Forge 1.20.4's bundled Mixin supports, so the client stopped during startup.
- The export command could not find the built mod after a successful build.

## 2026.3-1.0.2.16-beta

### New Content
- MCreator 2026.3.48716 stable support for the Forge 1.20.4 generator.
- ForgeGradle 7 workspace generation with the Forge renamer plugin, Gradle 9.9.2, a Java 25 toolchain, and Java 21 output.

### Changes
- Plugin metadata now targets MCreator 2026.3.48716 with the supported range `[202600348716, 202600399999]`, the Forge 49.2.13 build file version, and the CC BY-NC 4.0 data-standard description.
- The generated workspace uses the FG7 `minecraft.dependency` DSL, the Forge renamer for legacy SRG output, and a single Mixin configuration with a generated refmap.
- The generated mod archive is named `modid-1.0-srg.jar`, matching the renamer classifier and the generator `export_file` declaration.
- Project documentation moved to `docs/`, and the repository root now keeps only `LICENSE` and `CHANGELOG.md`.

### Fixes
Fixed 3 bug(s).
- Generated workspaces failed to configure on Gradle 9.x with ForgeGradle 6.
- Production Mixin discovery referenced a refmap configuration that did not match the generated refmap.
- The declared export archive did not match the artifact produced by the legacy reobfuscation pipeline.
