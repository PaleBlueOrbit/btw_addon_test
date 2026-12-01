# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A **direct-source fork of Better Than Wolves: Community Edition (BTW-CE 3.1.0)** for Minecraft 1.6.4. It was started from the BTW-CE Fabric addon template, but it is **not an addon**: there are **no Mixins and no separate mod**. The output is a standalone, modified BTW-CE jar (`fabric.mod.json` id `btw`) that replaces stock BTW-CE.

Approach: only the `.java` files being changed are copied into `src/main/java/` (same package path) and compiled against the prebuilt `BTW_dev.zip`. Everything else comes from that zip unchanged.

## Environment constraints (do not change)

- Apple Silicon Mac, but the build **must** use the **x64 Temurin JDK 17** (`/Library/Java/JavaVirtualMachines/temurin-17.jdk/Contents/Home`) under Rosetta. It's set via `org.gradle.java.home` in `gradle.properties` and in IntelliJ's Project SDK/Gradle JVM. The default Java 25 arm64 breaks Gradle 8.6 (class file major version 69) and can't load the x86_64 LWJGL 2 natives.
- `./gradlew runClient` doesn't open a visible window on macOS 27 (LWJGL 2/Cocoa issue). **Don't use it for testing.**

## Build & test

```sh
./gradlew build    # → build/libs/fabric-example-mod-<version>.jar
```

To test, copy the **main** jar from `build/libs/` (not `-sources.jar`) into a **Prism Launcher** BTW-CE instance in place of the stock BTW-CE jar, then launch from Prism. There are no automated tests.

`./install.sh` regenerates `build_BTW/BTW_dev/BTW_dev.zip`. Only re-run it when changing `btw_version` or the mappings version.

## How the build works

- **`BTW_dev.zip`**: vanilla 1.6.4 + BTW-CE classes merged and remapped to **named** mappings (`btw.community:mappings:1.0.3` over Legacy Fabric intermediary). `install.sh` builds it with `libs/tiny-remapper` and the custom `copyBtwJar` task.
- **`BTWJarReplacer`** (in `build.gradle`) is a Loom `MinecraftJarProcessor`. It swaps Loom's Minecraft jar for `BTW_dev.zip`, so `src/main/java` compiles against BTW's named classes. If the zip is missing it only prints `BTW_dev zip not found` and BTW classes won't resolve.
- **`jar`** packs `src/` output **first**, then all of `BTW_dev.zip`, with `DuplicatesStrategy.EXCLUDE`. That way edited classes and resources override the originals. Signature files are excluded.
- **`remapJar`** remaps the combined jar from named to intermediary. Vanilla classes become `net/minecraft/class_NNNN`. A few BTW-added classes stay in `net/minecraft/src/` because they have no intermediary entry.
- **`processResources`** does no token expansion on purpose. `src/main/resources/fabric.mod.json` is BTW-CE's real file, not a template.
- `src/main/resources/` holds BTW-CE's root resources copied out of `BTW_dev.zip`: `achievement/`, `assets/`, `programmer_art_assets/`, `templates/`, `fabric.mod.json`, `pack.mcmeta` and so on. Edit them there.

## Editing workflow

- **Read-only reference source** (full decompile, ~2,000 files): `~/Documents/minecraft-merged-bf2ae70461-1.6.4-btw.community.mappings.1_6_4.1.0.3-v2-sources/`
  - `btw/`: BTW blocks, items, tile entities, crafting and core (`btw/BTWMod.java`)
  - `net/minecraft/src/`: vanilla 1.6.4 classes, many heavily modified by BTW (`EntityPlayer`, `Block`, `Item`, `World`, `FoodStats` …)
  - `api/`: BTW addon API; `emi/`: bundled EMI
- To change a class, copy its file from the reference folder to the same package path under `src/main/java/`, then edit it. Don't try to compile the whole decompile; it has hundreds of decompiler errors. Fix decompiler quirks only in files you've copied.
- Search the reference folder to read classes you aren't changing. Don't copy files into `src/` just to read them.
