# MacOS Input Fixes NeoForge → Minecraft 26.2

## Result

The isolated branch `port/minecraft-26.2` contains a minimal, compilable
Minecraft 26.2 port. The final verification command completed successfully and
produced:

```text
build/libs/macos_input_fixes-26.07.18.jar
```

The main project `/Users/nkanf/NeoMCServer-longsur-core` was not modified; its
working tree remained clean on `feature/longsur-core-sync-v1` during the final
check.

## Baseline and selected versions

- Starting local branch: `master`, commit `04c8656`, tags `v26.1.2-10` and
  `v26.1.2-11`.
- Imported 26.1.2 baseline: upstream `minecraft-26.1.2` commit
  `6c30e8933ffbebda628fd05507b667681d4bcbfc`.
- Minecraft: `26.2`.
- NeoForge: `26.2.0.25-beta`.
- ModDevGradle: `2.0.140`.
- Java toolchain: 25.
- Declared ranges: Minecraft `[26.2,26.3)`, NeoForge `[26.2,)`.

The 26.1.2 baseline already performed the broad input API migration: it used
`KeyEvent`, `Window.handle()`, `InputQuirks`, and removed the obsolete
`ScreenMixin` and `PlayerInventoryMixin`. The 26.2 source/API check confirmed
those are still the relevant input touchpoints.

## 26.2 delta

The only source-level 26.2 fix required after the 26.1.2 baseline was:

```diff
- Minecraft.getInstance().screen == null
+ Minecraft.getInstance().gui.screen() == null
```

Minecraft 26.2 no longer exposes the old `Minecraft.screen` field. No native
JNI code, callback protocol, or input behavior flag was changed.

## Changed files

### 26.2 port delta from commit `0172957`

- `build.gradle` — use ModDevGradle `2.0.140`.
- `gradle.properties` — target Minecraft 26.2 / NeoForge 26.2.0.25-beta and
  update dependency ranges.
- `src/main/java/com/hamarb123/macos_input_fixes/mixin/MouseMixin.java` — use
  `Minecraft.gui.screen()`.
- `gradlew-curl` — copied/reused from
  `/Users/nkanf/NeoMCServer-longsur-core/projects/longsur-core/gradlew-curl`.
- `docs/migration/minecraft-26.2-port.md` — this report.

### Investigation documentation

- `docs/superpowers/specs/2026-07-18-minecraft-26.2-port-design.md` — approved
  migration design and scope.
- `docs/superpowers/plans/2026-07-18-minecraft-26.2-port.md` — implementation
  plan and verification checkpoints.

The imported 26.1.2 baseline also includes its upstream workflow/README and
input API changes; those are recorded in commit `0172957` and are not new 26.2
edits.

## Commands and evidence

All commands below were run from
`/Users/nkanf/compat-lab/mac-input-fixes-neoforged`:

```sh
./gradlew-curl --no-daemon --no-configuration-cache compileJava
./gradlew-curl --no-daemon --no-configuration-cache build
```

The first 26.2 compile probe resolved and generated the 26.2 sources, then
failed in Java compilation with the source error:

```text
MouseMixin.java:53: error: cannot find symbol
    Minecraft.getInstance().screen
```

The wrapper reported no new downloadable dependency URL after that failure.
After changing the field access to `Minecraft.getInstance().gui.screen()`,
`compileJava` passed. The complete `build` then passed with no tests present.

The build emitted one non-fatal warning:

```text
AbstractContainerScreen.getSlotUnderMouse() is deprecated and marked for removal
```

The jar inspection confirmed the expanded metadata declares Minecraft 26.2
and NeoForge 26.2 ranges, and the packaged Mixin list references classes that
are present in the jar. The wrapper checksum matches the main-project source:

```text
8aa5da192f028a3997feeb49ff377b49707031b2235768f8792d5a80f6608488
```

## Failure classification

- **Network:** no blocking network failure observed. The first build fetched
  the required Minecraft/NeoForge artifacts and completed source generation.
- **Source/API:** one 26.2 source error, fixed in `MouseMixin.java`.
- **Warnings:** one `getSlotUnderMouse()` deprecation warning remains.

## Remaining risks

1. The build tooling currently prints that Minecraft `26.2` is an unknown
   version and uses the latest known `26.1-snapshot-2` capabilities with an
   updated Minecraft version. This is a tooling compatibility risk even though
   this build completed successfully.
2. No Minecraft client was launched in this migration pass. macOS JNI loading,
   Cocoa event registration, smooth/momentum scrolling, physical Control vs
   Command behavior, duplicate Tab/Escape suppression, and Command+Q blocking
   remain runtime validation items.
3. The Mixin configuration retains `JAVA_21` while the project compiles with
   Java 25. The compiler accepted it, but a macOS client launch should verify
   that the runtime Mixin version accepts the configuration and all injection
   points.
4. `getSlotUnderMouse()` should be migrated to its replacement before a future
   release where the method is removed; it is not required for this successful
   26.2 compile.
