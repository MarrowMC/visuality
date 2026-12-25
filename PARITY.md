# Visuality Parity Manifest

- **Upstream:** `https://github.com/PinkGoosik/visuality`
- **Pinned version:** `0.8.0+26.4` (branch `26.4`, commit `157eac62388ca5d8b6212e347a13ef12b9ac795e`)
- **Upstream license:** `MIT` (blob `98b5446b6ea6296f63b132811d74a004efa3546b`)
- **Target:** Standalone vanilla Minecraft `26.4.1`, Marrow `side: .Client` (zero `CAP_WORLD_WRITE`)
- **Snapshot verified:** `snap-bb690a97` (`marrow 0.3.7`, `SDK_SCHEMA_HASH = 0xEFD215AE648041DD`, `ABI_SCHEMA_HASH = 0x85489C13272F9C82`, `567` opcodes)
- **Status:** `100%` (`0` `todo`, `0` `blocked`, `0` stubs)

> **Note on upstream `0.8.0+26.4` scope:** Upstream `VisualityParticles.java` registers exactly 13 `SimpleParticleType`s (no spore, bubble, petal, or explosion particles exist in `0.8.0+26.4`). `big_slime_blob_0..2.png` are pre-colored green, and upstream comments out `SlimeParticle.setColor` and the `slimeColor` / `sparkleEnabled` UI rows; both config fields are retained in `config.blood` for exact schema parity.

## 1. Surface Counts

| Surface | Upstream Count | Ported | Status |
| --- | ---: | ---: | --- |
| Blocks / Items / Creative Tabs / Recipes / Worldgen / Entities / Effects / Fluids / Sounds / Keybinds / Networking | 0 | 0 | `done` |
| `SimpleParticleType` registrations (`VisualityParticles`) | 13 | 13 | `done` |
| `Particle` subclasses | 7 | 7 | `done` |
| Particle descriptor JSONs (`assets/visuality/particles/*.json`) | 13 | 13 | `done` |
| Particle PNG textures (`assets/visuality/textures/particle/*.png`) | 36 | 36 (25 MIT + 11 clean-room MIT `soul_0..10.png`) | `done` |
| Mod icon (`assets/visuality/icon.png`) | 1 | 1 | `done` |
| Language files (`assets/visuality/lang/*.json`) | 12 | 12 (18 keys each, `216` `MLOC2` entries) | `done` |
| Config fields (`VisualityConfig`, incl. `waterCircles.*`) | 15 | 15 | `done` |
| Config-driven registries | 3 | 3 | `done` |
| Client-side triggers (5 mixins + 1 event) | 7 | 7 | `done` |
| Config screen + Mod Menu entry | 1 + 1 | 1 + 1 (`MCAT` + `SCREEN_EVENT_OPEN_CONFIG`) | `done` |
| Client command (Brigadier-registered) | 0 (Marrow UX) | 1 (`/visuality`) | `done` |

## 2. Particles & Physics (`VisualityParticles` + `particle/*.java`)

| ID | Upstream Class | Frames | Physics / Rendering | Status |
| --- | --- | --- | --- | --- |
| `visuality:sparkle` | `SparkleParticle` | 6 (`sparkle_0..5`) | Stationary, life `5..8`, scale `1.1`, fullbright `0x00F000F0`, `TRANSLUCENT` | `done` |
| `visuality:bone` | `SolidFallingParticle` | 1 (`bone`) | `RisingParticle` (`0.96` friction), scale `1.1..1.6`, random fixed `roll`, `age==1` pop, `age<=10` `yd -= 0.05 + age/200`, half-life fade, ground `+0.1` settle; `TBL_PARTICLE` `PHYSICS \| FADE_HALF \| TRANSLUCENT` | `done` |
| `visuality:wither_bone` | `SolidFallingParticle` | 1 (`wither_bone`) | Same as `bone` | `done` |
| `visuality:emerald` | `SolidFallingParticle` | 1 (`emerald`) | Same as `bone` | `done` |
| `visuality:feather` | `FeatherParticle` | 1 (`feather`) | `RisingParticle`, scale `0.85..1.35`, spin `+-0.03` wrapped `[0, 2pi]`, freezes `landedRoll`, `age==1` pop, `age<=10` `yd -= 0.05`, half-life fade, ground settle; `TBL_PARTICLE` `PHYSICS \| FADE_HALF \| TRANSLUCENT` | `done` |
| `visuality:cold_feather` | `FeatherParticle` | 1 (`cold_feather`) | Same as `feather` | `done` |
| `visuality:warm_feather` | `FeatherParticle` | 1 (`warm_feather`) | Same as `feather` | `done` |
| `visuality:small_slime_blob` | `SlimeParticle` | 2 random (`_1, _2`) | Alpha `0.8`, `vel *= 0.1`, gravity `1.0`, scale `1.0..1.5`, life `10..16`, half-life fade, ground settle; `TBL_PARTICLE` `PHYSICS \| RANDOM_SPRITE \| FADE_HALF \| TRANSLUCENT` | `done` |
| `visuality:medium_slime_blob` | `SlimeParticle` | 3 random (`_0.._2`) | Same as small, scale `1.0..1.5` | `done` |
| `visuality:big_slime_blob` | `SlimeParticle` | 3 random (`_0.._2`) | Same as small, scale `2.0..2.5` | `done` |
| `visuality:charge` | `ChargeParticle` | 7 (`c0, empty, c1, empty, c2, empty, c3`) | Stationary, life `8..11`, scale `1.25`, world-lit, `TRANSLUCENT` | `done` |
| `visuality:water_circle` | `WaterCircleParticle` | 5 (`water_circle_0..4`) | Stationary, life `5..7`, scale `2.0..3.0`, flat horizontal `Axis.XP(-90)`, blended biome water tint when `colored`, half-life fade; `TBL_PARTICLE` `FLAT_HORIZONTAL \| FADE_HALF \| BIOME_WATER_TINT \| TRANSLUCENT` (`0xFFFFFFFF` base) | `done` |
| `visuality:soul` | `SoulParticle` | 11 (`soul_0..10`, clean-room MIT) | `xd/zd in [-0.1, 0.1]`, `yd in [0.1, 0.2]`, life `16..20`, scale `3.0..4.0`, world-lit, `TRANSLUCENT` | `done` |
| External `SimpleParticleType` in `hitParticleEntries` | `HitParticleRegistry` | Vanilla / other mod | Validated against `Data.registry_ids("minecraft:particle_type")` and spawned via `Gpu.spawn_client_particle` (no `CAP_WORLD_WRITE`) | `done` |
| `Options.particles()` + 32-block limiter + `Minecraft.isPaused()` | `ClientLevel.doAddParticle` | - | `Ui.client_option_int_get(CLIENT_OPT_PARTICLES)` (`ALL`/`DECREASED`/`MINIMAL`), exact `calculateParticleLevel`, `1024.0` sq cutoff, and `CAMERA_FLAG_PAUSED` / `HUD_BAR_FLAG_PAUSED` freeze | `done` |
| Resource-pack overrides & `F3+T` reload | `ParticleResources` | - | Detects `WorldRead.appearance_epoch()` changes, invalidates caches, checks `Data.list_data_resources`/`read_data_resource` (`DATA_DOMAIN_CLIENT`) + `image.decode_png_rgba8`, destroys & re-uploads atlas with zero GPU leak | `done` |
| Strict particle pool & per-tick spawn caps | Marrow safety | - | `MAX_PARTICLES = 2048`, `MAX_SPAWNS_PER_TICK = 256`, single 128x128 atlas destroyed on `on_shutdown`, `@budget(max_heap_allocs: 0)` hot path | `done` |

## 3. Client-Side Triggers

| Trigger | Upstream Source | Exact Behavior & Marrow Primitive | Status |
| --- | --- | --- | --- |
| Shiny blocks | `BlockMixin.animateTick` | 667x r=16 + 667x r=32 triangular samples; 6 faces; `!BLOCK_SOLID_RENDER`; `rand > 0.8`; `0.5 + 0.5625 * step` | `done` |
| Soul sand/soil ambient | `BlockMixin.animateTick` | `#minecraft:wither_summon_base_blocks`, `BLOCK_AIR` above, `rand > 0.995`, `(x+r, y+1.1, z+r)` | `done` |
| Soul sand/soil sprint | `EntityMixin.spawnSprintParticle` | Local player + non-local entities (`ENTITY_FLAG_{SPRINTING,IN_WATER,IN_LAVA,SPECTATOR,SNEAKING,DEAD}`), `getOnPosLegacy()` in `#minecraft:wither_summon_base_blocks`, `rand(5) == 0`, `(x, y+0.1, z)` | `done` |
| Shiny armor (mobs/other players) | `LivingEntityMixin.tick` | `FEET 0.25`, `LEGS 0.65`, `CHEST 1.1`, `HEAD 1.65/1.85`, `rand(20 - n*2) == 0`, skips baby `Zombie` subclasses via `ENTITY_FLAG_BABY` | `done` |
| Shiny armor (local player 3rd person) | `LivingEntityMixin.tick` | Only when `Gpu.camera_state().camera_type != CAMERA_TYPE_FIRST_PERSON` | `done` |
| Charged creeper sparks | `CreeperEntityMixin.tick` | Alive `minecraft:creeper` with `ENTITY_FLAG_POWERED`, `rand(20) == 0`, `(x+r*2-1, y+r+1, z+r*2-1)` | `done` |
| Entity hit particles | `LivingEntityMixin.hurtClient` | `WorldRead.client_damage_events` (`HURT_CLIENT` + `DAMAGE_EVENT`, deduped by 10-tick `HitCooldownTable`), `LivingEntity` attacker, `count = rand(3)` or `(int)(ATTACK_DAMAGE * 0.5)` (with `item_attribute_modifier` fallback), `0..=min(count, 10)`, `Chicken` `COLD`/`WARM`/`TEMPERATE` via `target_variant_hash` / `entity_visual_meta` | `done` |
| Slime landing blobs | `SlimeEntityMixin` | `Gpu.set_particle_filter` (`INTERCEPT`, `SCOPE_ENTITY_TICK`, `minecraft:slime`) + `poll_intercepted_particles`; replaces vanilla `minecraft:item_slime` with size `1`/`2`/`>=3` blobs while `/particle minecraft:item_slime`, `SlimeBlock`, and `MagmaCube` stay untouched | `done` |
| Rain water circles | `CirclesOnWaterEvent` | Overworld, `rain > 0.2`, not paused, not `MINIMAL`, not `PLAYER_FLAG_UNDER_WATER`, `heightmap_y(MOTION_BLOCKING)`, `biome_climate_at` (`PRECIP_RAIN`, `WARM_ENOUGH_TO_RAIN`, `CAN_HAVE_WEATHER`, blended `water_rgb`), `WATER` amount `8` + air above | `done` |

## 4. Config, GUI, Commands, and Localization

| Item | Upstream | Port | Status |
| --- | --- | --- | --- |
| `slimeEnabled` (`true`) | `VisualityConfig` + ClothConfig | `config.blood` + `General` tab | `done` |
| `slimeColor` (`8978297`) | `VisualityConfig` (commented out in UI & `SlimeParticle`) | `config.blood` (retained for schema fidelity) | `done` |
| `chargeEnabled` (`true`) | `VisualityConfig` + ClothConfig | `config.blood` + `General` tab | `done` |
| `sparkleEnabled` (`true`) | `VisualityConfig` (commented out in UI, unused) | `config.blood` (retained for schema fidelity) | `done` |
| `soulEnabled` (`true`) | `VisualityConfig` + ClothConfig | `config.blood` + `General` tab | `done` |
| `waterCircles.{enabled,colored,density,radius}` (`true,true,10,16`) | `VisualityConfig` + ClothConfig | `config.blood` + `General` tab (clamped `0..256`, `0..64`) | `done` |
| `hitParticlesEnabled` + `hitParticleEntries` (7 defaults) | `VisualityConfig` + ClothConfig | `config.blood` + `General`/`Hit` tabs | `done` |
| `shinyArmorEnabled` + `shinyArmorEntries` (8 defaults, `#tag` supported) | `VisualityConfig` + ClothConfig | `config.blood` + `General`/`Armor` tabs | `done` |
| `shinyBlocksEnabled` + `shinyBlockEntries` (4 defaults, `#tag` supported) | `VisualityConfig` + ClothConfig | `config.blood` + `General`/`Blocks` tabs | `done` |
| Mod Menu config-screen entry | `VisualityModMenu` | `MCAT` metadata + `has_config_screen: true` + `on_screen_lifecycle` (`SCREEN_EVENT_OPEN_CONFIG`, works on `TitleScreen` and in-world) | `done` |
| `/visuality` client command | Marrow UX | Brigadier `commands:` spec (`config`, `reload`, `reset`, `status`, `toggle <opt>`) | `done` |
| 12 locale files (`en_us` + 11 translations) | `assets/visuality/lang/*.json` | All 12 bundled (`216` `MLOC2` entries), zero em dashes | `done` |
| `ColorsUtils` & `SlimeColors` constants | `util/*.java` | `defs.blood` (`SLIME_COLOR_VANILLA`, `RAINBOW_*`, `random_rainbow_color`) | `done` |
| `docs/cover.webp` + E2E + demo video | Release gate | Real standalone MC `26.4.1` captures | `done` |