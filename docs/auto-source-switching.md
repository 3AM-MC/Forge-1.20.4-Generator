# Automatic source switching

Generated Forge 1.20.4 workspaces choose their repositories at configuration
time instead of hard-coding a repository order. The behaviour lives in
`workspacebase/settings.gradle` (plugin management) and
`workspacebase/build.gradle` (dependency resolution); both read the same
profile.

## Profiles

| Profile | Aliases | Behaviour |
| --- | --- | --- |
| `auto` | `mirrors` | Probe the public endpoints, probe the regional candidates, cache the winner |
| `official` | `public` | Public repositories only |
| `cn` | `china` | China mirrors first, public fallbacks after |
| `ru` | `russia` | GitVerse and Google Central first, public fallbacks after |

## Selection order

1. `-PmcreatorMavenMirror` or `-PnetworkProfile`
2. `MCREATOR_MAVEN_MIRROR` or `MCREATOR_NETWORK_PROFILE`
3. `auto`

An unknown value fails the build with `Unknown network profile "<value>". Valid
values: auto, official, cn, ru (aliases: public, china, russia, mirrors).` so a
typo never silently changes the network policy.

## Probing

Every probe is an HTTP GET with a 2 second connect and read timeout, a
`Range: bytes=0-255` request, and `Accept-Encoding: identity`. A probe counts as
reachable when the status is 200-399, the body is not empty, and the body does
not start with an HTML document. Repository proxies answer with HTML error
pages, so the body check matters.

Public endpoints:

1. `maven.minecraftforge.net/net/minecraftforge/forge/maven-metadata.xml`
2. `maven.minecraftforge.net/net/minecraftforge/gradle/ForgeGradle/maven-metadata.xml`
3. `repo.maven.apache.org/maven2/org/slf4j/slf4j-api/maven-metadata.xml`
4. `plugins.gradle.org/m2/org/gradle/toolchains/foojay-resolver-convention/org.gradle.toolchains.foojay-resolver-convention.gradle.plugin/maven-metadata.xml`

`auto` resolves in this order:

1. A fresh cache entry wins immediately, so a normal build issues no probes.
2. When every public endpoint answers, use `official`.
3. Otherwise probe the regional candidates and pick the fastest; equal latency
   is broken by the system locale (`ru` locale prefers `ru`, everything else
   prefers `cn`).
4. When nothing answers, keep `official` and report the source as `fallback`.

## Cache

Probed results are cached for 30 minutes in

```
<gradle-user-home>/caches/generator-forge-1.20.4/network-profile.properties
```

with two keys, `profile` and `timestamp`. A forced profile never writes the
cache, so a one-off `-PnetworkProfile=official` build does not pin later builds.

## Repository order per profile

Plugin management keeps `mavenLocal()` first, then the profile's mirrors, then
Gradle Plugin Portal and MinecraftForge.

Dependency resolution keeps the ForgeGradle mavenizer,
`fg.forgeMaven`, `fg.minecraftLibsMaven`, and Maven Central; the profile decides
whether the regional mirrors come before or after them. BMCLAPI is restricted to
`net.minecraftforge.*` and `net.minecraft.*` groups because it serves Minecraft
artifacts only.

Every repository handler enables Gradle's
`allowInsecureContinueWhenDisabled`: a public repository disabled by a
connection error no longer aborts resolution before the mirrors are tried.

## Gradle user home

`gradlew` and `gradlew.bat` export `GRADLE_USER_HOME` to
`<workspace>/caches/gradle` when the host does not define it, and to
`<WORKSPACE_ROOT>/caches/gradle` when MCreator provides `WORKSPACE_ROOT`. The
cache file follows that location, so a workspace stays self-contained.
