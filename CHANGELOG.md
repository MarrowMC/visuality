# Changelog

All notable changes to the unofficial Marrow port of Visuality are recorded here.

## 2026-12-25 v0.0.1

### Highlights

- Initial 100% parity unofficial Marrow port of [PinkGoosik/visuality](https://github.com/PinkGoosik/visuality) `0.8.0+26.4` (`157eac62388ca5d8b6212e347a13ef12b9ac795e`) in Blood for standalone vanilla Minecraft `26.4.1` (`side: .Client`, no `WorldWrite` capability).
- Ships all 13 `visuality:*` particle types, all 7 client-side triggers, a native 4-tab `kit_vanilla` config screen, Mod Menu integration, a Brigadier-completed `/visuality` client command, and all 12 upstream translations.
- Replaces upstream `soul_0.png` through `soul_10.png` with 11 original clean-room MIT sprites after an alpha-mask audit identified them as recolors of vanilla soul particles.

### Particles & Rendering

#### Improvements

- Registered all 13 `visuality:*` `SimpleParticleType` entries in `MCNT` `TBL_PARTICLE` with `PART_FLAG_FULLBRIGHT`, `PART_FLAG_FLAT_HORIZONTAL`, `PART_FLAG_RANDOM_SPRITE`, `PART_FLAG_FADE_HALF`, `PART_FLAG_BIOME_WATER_TINT`, `PART_FLAG_PHYSICS`, and `PART_FLAG_TRANSLUCENT`.
- Added a zero-allocation, pre-allocated 2,048-particle pool (`256` spawns/tick cap) implementing exact physics for all 7 upstream `Particle` subclasses, back-to-front sorting, initial-frame world-light sampling, and a single 128x128 nearest-neighbor RGBA8 atlas drawn via `Gpu.vfx_draw`.
- Added `F3+T` resource-reload handling via `WorldRead.appearance_epoch()`, applying native-size resource-pack PNG overrides for `visuality:textures/particle/*.png` and destroying the previous atlas handle without GPU leaks.
- Added full `Options.particles()` (`ALL`, `DECREASED`, `MINIMAL`), 32-block distance limiter, and `Minecraft.isPaused()` gating (including frozen interpolation while paused).

### Client Triggers

#### Improvements

- Added fullbright `sparkle` particles on exposed faces of configurable shiny blocks (using exact `BLOCK_SOLID_RENDER` and `#tag` matching) and on living entities wearing configurable shiny armor, including the local player in third-person (`F5`) and excluding baby zombies.
- Added `hitParticles` driven by `WorldRead.client_damage_events` with `minecraft:attack_damage` scaling, 10-tick per-entity cooldown, temperate/cold/warm chicken feather variants, and `Gpu.spawn_client_particle` support for custom external `SimpleParticleType` entries validated against `minecraft:particle_type`.
- Added `slime` landing blob replacement via `Gpu.set_particle_filter` (`INTERCEPT`, `SCOPE_ENTITY_TICK`, `minecraft:slime`), matching `AbstractCubeMob.getSize()` while keeping `/particle minecraft:item_slime`, slime blocks, and magma cubes untouched.
- Added blinking `charge` sparks around powered creepers (`ENTITY_FLAG_POWERED`).
- Added ambient and sprinting `soul` wisps on `#minecraft:wither_summon_base_blocks` for both the local player and nearby entities.
- Added flat horizontal `water_circle` rain ripples on open, full-level Overworld water surfaces using `heightmap_y(MOTION_BLOCKING)`, `biome_climate_at` (skipping dry and snowy biomes and roofed pools), `PLAYER_FLAG_UNDER_WATER`, and blended biome water tints.

### Config, UI & Commands

#### Improvements

- Added all 15 `VisualityConfig` fields persisted to `config/visuality.bcfg` with bounded, fail-closed parsers (accepting comma-separated lists, JSON arrays, and explicit `[]` empty lists).
- Added a native 4-tab `kit_vanilla` config screen (`General`, `Hit`, `Armor`, `Blocks`) with live preview, inline entry add/remove and validation, two-step `Escape`, backdrop click capture, HUD exclusion, and `MCAT` `SCREEN_EVENT_OPEN_CONFIG` support for Mod Menu.
- Added the Brigadier-registered `/visuality [config|reload|reset|status|toggle <option>]` client command and all 12 upstream locale files (`216` `MLOC2` entries).

### Credits

- Thanks to PinkGoosik (Alexey Belyaev) and upstream Visuality contributors for the original MIT-licensed mod. This is an unofficial Marrow port and is not affiliated with or endorsed by the upstream author.