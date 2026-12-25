# Visuality Parity Manifest

- **Upstream:** `https://github.com/PinkGoosik/visuality`
- **Pinned version:** `0.8.0+26.4` (branch `26.4`, commit `157eac62388ca5d8b6212e347a13ef12b9ac795e`)
- **Upstream license:** `MIT` (blob `98b5446b6ea6296f63b132811d74a004efa3546b`)
- **Target:** Standalone vanilla Minecraft `26.4.1`, Marrow `side: .Client` (zero `CAP_WORLD_WRITE`)
- **Snapshot audited:** `snap-259ac118` (`marrow 0.3.7`, `SDK_SCHEMA_HASH = 0xC445AA1F434E8AB4`, `440` opcodes, `54` hooks) plus `origin/main` through `97fbdac7e`
- **Status:** `BLOCKED_ON_CORE` (do not tag `v0.0.1` or register until every `blocked:*` row reaches `done`)

## 1. Surface Counts

| Surface | Upstream Count | Ported | Notes |
| --- | ---: | ---: | --- |
| Blocks / Items / Creative Tabs / Recipes / Worldgen / Entities / Effects / Fluids / Sounds / Keybinds / Networking | 0 | 0 | Pure client-side cosmetic particle mod |
| `SimpleParticleType` registrations (`VisualityParticles`) | 13 | 13 | Registered in `MCNT` `TBL_PARTICLE` (`defs.blood`) |
| `Particle` subclasses | 7 | 7 | Exact physics in `particles.blood` (`@budget(max_heap_allocs: 0)`) |
| Particle descriptor JSONs (`assets/visuality/particles/*.json`) | 13 | 13 | Exact upstream frame lists |
| Particle PNG textures (`assets/visuality/textures/particle/*.png`) | 36 | 36 | 25 original MIT + 11 clean-room MIT `soul_0..10.png` |
| Mod icon (`assets/visuality/icon.png`) | 1 | 1 | 512x512 original MIT |
| Language files (`assets/visuality/lang/*.json`) | 12 | 12 | 18 keys each (`216` `MLOC2` entries) |
| Config fields (`VisualityConfig`, incl. `waterCircles.*`) | 15 | 15 | Persisted in `config/visuality.bcfg` |
| Config-driven registries | 3 | 3 | `HitParticleRegistry`, `ShinyArmorRegistry`, `ShinyBlockRegistry` |
| Client-side triggers (5 mixins + 1 event) | 7 | 7 pure / 3 partial-or-live | See Section 3 |
| Config screen + ModMenu entry | 1 + 1 | 1 + pending | 4-tab `kit_vanilla` screen; `MCAT` landed in `#608` (post-`snap-259ac118`) |
| Client command | 0 (Marrow UX) | 1 | `/visuality [config\|reload\|reset\|status\|toggle <opt>]` |

## 2. Particles & Physics (`VisualityParticles` + `particle/*.java`)

| ID | Upstream Class | Frames | Physics / Rendering | Status |
| --- | --- | --- | --- | --- |
| `visuality:sparkle` | `SparkleParticle` | 6 (`sparkle_0..5`) | Stationary, life `5..8`, scale `1.1`, fullbright `0x00F000F0`, translucent | `done` |
| `visuality:bone` | `SolidFallingParticle` | 1 (`bone`) | `RisingParticle` (`0.96` friction), scale `1.1..1.6`, random fixed `roll`, `age==1` pop, `age<=10` `yd -= 0.05 + age/200`, half-life fade, ground `+0.1` settle | `done` (pool) / `blocked:GAP-VIS-02` (`/particle` parity) |
| `visuality:wither_bone` | `SolidFallingParticle` | 1 (`wither_bone`) | Same as `bone` | `done` (pool) / `blocked:GAP-VIS-02` (`/particle` parity) |
| `visuality:emerald` | `SolidFallingParticle` | 1 (`emerald`) | Same as `bone` | `done` (pool) / `blocked:GAP-VIS-02` (`/particle` parity) |
| `visuality:feather` | `FeatherParticle` | 1 (`feather`) | `RisingParticle`, scale `0.85..1.35`, spin `+-0.03` wrapped `[0, 2pi]`, freezes `landedRoll`, `age==1` pop, `age<=10` `yd -= 0.05`, half-life fade, ground settle | `done` (pool) / `blocked:GAP-VIS-02` (`/particle` parity) |
| `visuality:cold_feather` | `FeatherParticle` | 1 (`cold_feather`) | Same as `feather` | `done` (pool) / `blocked:GAP-VIS-02` (`/particle` parity) |
| `visuality:warm_feather` | `FeatherParticle` | 1 (`warm_feather`) | Same as `feather` | `done` (pool) / `blocked:GAP-VIS-02` (`/particle` parity) |
| `visuality:small_slime_blob` | `SlimeParticle` | 2 random (`_1, _2`) | Alpha `0.8`, `vel *= 0.1`, gravity `1.0`, scale `1.0..1.5`, life `10..16`, half-life fade, ground settle, pre-colored green (upstream `0.8.0` disables `setColor`) | `done` (pool) / `blocked:GAP-VIS-02` (`/particle` random sprite) |
| `visuality:medium_slime_blob` | `SlimeParticle` | 3 random (`_0.._2`) | Same as small, scale `1.0..1.5` | `done` (pool) / `blocked:GAP-VIS-02` (`/particle` random sprite) |
| `visuality:big_slime_blob` | `SlimeParticle` | 3 random (`_0.._2`) | Same as small, scale `2.0..2.5` | `done` (pool) / `blocked:GAP-VIS-02` (`/particle` random sprite) |
| `visuality:charge` | `ChargeParticle` | 7 (`c0, empty, c1, empty, c2, empty, c3`) | Stationary, life `8..11`, scale `1.25`, world-lit, translucent | `done` |
| `visuality:water_circle` | `WaterCircleParticle` | 5 (`water_circle_0..4`) | Stationary, life `5..7`, scale `2.0..3.0`, flat horizontal `Axis.XP(-90)`, biome water tint when `colored`, half-life fade | `done` (pool) / `blocked:GAP-VIS-02` (`/particle` flat + tint) |
| `visuality:soul` | `SoulParticle` | 11 (`soul_0..10`, clean-room MIT) | `xd/zd in [-0.1, 0.1]`, `yd in [0.1, 0.2]`, life `16..20`, scale `3.0..4.0`, world-lit | `done` |
| Arbitrary external `SimpleParticleType` in `hitParticleEntries` | `HitParticleRegistry` | Vanilla / other mod | Client-side `ClientLevel.addParticle` without `CAP_WORLD_WRITE` | `blocked:GAP-VIS-02` |
| `Options.particles()` (`ALL`/`DECREASED`/`MINIMAL`) + 32-block limiter + `Minecraft.isPaused()` | `ClientLevel.doAddParticle` | - | Pool implements exact `calculateParticleLevel` and `1024.0` sq cutoff; reading live `Options.particles()` and `Minecraft.isPaused()` is blocked | `blocked:GAP-VIS-01` |
| Strict particle pool & per-tick spawn caps | Marrow safety | - | `MAX_PARTICLES = 2048`, `MAX_SPAWNS_PER_TICK = 256`, single 128x128 atlas destroyed on `on_shutdown`, zero-alloc hot path | `done` |

## 3. Client-Side Triggers

| Trigger | Upstream Source | Exact Behavior | Status |
| --- | --- | --- | --- |
| Shiny blocks | `BlockMixin.animateTick` | 667x r=16 + 667x r=32 triangular samples; 6 faces; `!isSolidRender()`; `rand > 0.8`; `0.5 + 0.5625 * step` | `blocked:GAP-VIS-01` (live now for ores/amethyst; needs `Options.particles()` + `isPaused()`; minor `BLOCK_SOLID_RENDER` in `GAP-VIS-07`) |
| Soul sand/soil ambient | `BlockMixin.animateTick` | `#minecraft:wither_summon_base_blocks`, `above.isAir()`, `rand > 0.995`, `(x+r, y+1.1, z+r)` | `blocked:GAP-VIS-01` (live now; needs `Options.particles()` + `isPaused()`) |
| Soul sand/soil sprint | `EntityMixin.spawnSprintParticle` | `canSpawnSprintParticle()`, `getOnPosLegacy()` in `#minecraft:wither_summon_base_blocks`, `rand(5) == 0`, `(x, y+0.1, z)` | `blocked:GAP-VIS-01,GAP-VIS-04` (local player live now; non-local entities need `ENTITY_FLAG_IN_LIQUID`) |
| Shiny armor (mobs/other players) | `LivingEntityMixin.tick` | `FEET 0.25`, `LEGS 0.65`, `CHEST 1.1`, `HEAD 1.65/1.85`, `rand(20 - n*2) == 0`, skip baby `Zombie` | `blocked:GAP-VIS-01,GAP-VIS-04` (live now via `entity_item` slots `2..5`; baby `Zombie` skip needs `ENTITY_FLAG_BABY`) |
| Shiny armor (local player 3rd person) | `LivingEntityMixin.tick` | Only when `!options.getCameraType().isFirstPerson()` | `blocked:GAP-LZ-06` (`Gpu.camera_state().camera_type` stuck at `0` until `compute_active_caps` maps `ABI_CAP_RENDER`) |
| Charged creeper sparks | `CreeperEntityMixin.tick` | Alive `Creeper` with `isPowered()`, `rand(20) == 0`, `(x+r*2-1, y+r+1, z+r*2-1)` | `blocked:GAP-VIS-04` (pure rule tested; needs `ENTITY_FLAG_POWERED`) |
| Entity hit particles | `LivingEntityMixin.hurtClient` | `LivingEntity` attacker, `ticksDelay = 10`, `count = rand(3)` or `(int)(ATTACK_DAMAGE * 0.5)`, `0..=min(count, 10)`, `Chicken` `COLD`/`WARM` feather variants | `blocked:GAP-VIS-02,GAP-VIS-03,GAP-VIS-04` (pure rule tested) |
| Slime landing blobs | `SlimeEntityMixin` | Redirect `AbstractCubeMob.tick` `Level.addParticle` for `EntityTypes.SLIME`; suppress vanilla `item_slime`; size `1`/`2`/`>=3` | `blocked:GAP-VIS-04,GAP-VIS-05` (pure rule tested) |
| Rain water circles | `CirclesOnWaterEvent` | Overworld, raining (`> 0.2`), not paused, not `MINIMAL`, not `isUnderWater()`, `MOTION_BLOCKING` heightmap, `getPrecipitationAt == RAIN && warmEnoughToRain`, `WATER` amount `8` + air above, `BiomeColors.getAverageWaterColor` tint | `blocked:GAP-VIS-01,GAP-VIS-04,GAP-VIS-06` (pure rule tested) |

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
| Mod Menu config-screen entry | `VisualityModMenu` | Wire `MCAT` (`#608`) on next snapshot | `blocked:GAP-VIS-07` |
| `/visuality` client command | N/A (replaces Mod Menu entry before `#608`) | `config`, `reload`, `reset`, `status`, `toggle <opt>` | `done` |
| 12 locale files (`en_us` + 11 translations) | `assets/visuality/lang/*.json` | All 12 bundled (`216` `MLOC2` entries), zero em dashes | `done` |
| `ColorsUtils` & `SlimeColors` constants | `util/*.java` | `defs.blood` (`SLIME_COLOR_VANILLA`, `RAINBOW_*`, `random_rainbow_color`) | `done` |
| `docs/cover.webp` + full release E2E & `.webm` | Release gate | Capture after `GAP-VIS-01..07` + `GAP-LZ-06` land | `blocked:GAP-VIS-01` |