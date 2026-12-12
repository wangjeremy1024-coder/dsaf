# Client Mod (Fabric, Minecraft 26.2)

Client-side only. Requires Java 25, Fabric Loader 0.19.3+, Fabric API 0.161.1+26.2.

## What it does
- **Bundled texture pack** (cxkN's 2.5k): lives in `src/main/resources/assets/minecraft`, so it is always on
  and any pack you enable in the Resource Packs screen still overrides it.
  `pack.mcmeta` was dropped because the mod itself is now the pack.
  The OptiFine CIT files are kept in `assets/minecraft/optifine` (only used if a CIT mod is installed).
- **See-through totem pop**: the pack's small totem is shown while it pops. A translucent copy of the
  vanilla totem texture is generated at build time (`totem_pop_alpha` in `gradle.properties`, default 0.65)
  and used only for the "fixed" display context (pop animation + item frames).
- **/hitboxes** opens the settings menu:
  - per-entity hex color for every entity type (search box + pages, Reset button per row)
  - default color for entities you did not customize
  - toggles for custom hitbox colors and look lines
  - reach highlight: on/off, color, tint strength, include mobs, color the hitbox too
  Settings save to `config/clientmod.json` when you press Done.
- Show hitboxes with **F3+B**; they use your colors.
- **/coords** prints your position.

## Build
1. `gradle wrapper --gradle-version 9.5.1` (once)
2. `./gradlew build`, jar is in `build/libs/` (the one without `-sources`)
3. `./gradlew runClient` to test.

## If something does not work
The three rendering hooks (`mixin/` folder) target Minecraft internals by name and use `require = 0`, so if a
name changed in 26.2 the game still starts and only that feature is skipped. The log will not complain, so
if the hitbox colors or the tint do nothing, send the build errors / `latest.log` and the hook can be fixed.
