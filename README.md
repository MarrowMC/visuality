# Visuality (Unofficial Marrow Port)

An **unofficial Marrow port** of [PinkGoosik/visuality](https://github.com/PinkGoosik/visuality) (`0.8.0+26.4`, MIT) written from scratch in Blood for standalone vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with PinkGoosik (Alexey Belyaev) or Mojang Studios.

> **Status:** In progress (`BLOCKED_ON_CORE`, unreleased). No `v0.0.1` tag is cut until the remaining client-side Marrow SDK primitives in `PARITY.md` land and pass full live E2E verification.

## What Works Today

- **Pure client-side (`side: .Client`):** Zero `CAP_WORLD_WRITE` and zero server-side mod requirement.
- **All 13 `visuality:*` particle types** registered in `MCNT` `TBL_PARTICLE` (`sparkle`, `bone`, `wither_bone`, `feather`, `cold_feather`, `warm_feather`, `small_slime_blob`, `medium_slime_blob`, `big_slime_blob`, `charge`, `water_circle`, `emerald`, `soul`) with all 13 descriptor JSONs and 36 PNGs (including 11 clean-room MIT `soul_0..10.png` replacements; see `THIRD_PARTY_NOTICES.md`).
- **Zero-allocation particle pool & renderer:** Pre-allocated 2,048-particle pool (`256` spawns/tick cap), exact physics for all 7 upstream `Particle` subclasses, back-to-front sorting, flat horizontal water-circle quads, fullbright sparkles, world-light shading, and a single 128x128 nearest-neighbor RGBA8 atlas drawn through `Gpu.vfx_draw` and freed on shutdown.
- **Live triggers on `snap-259ac118`:** Sparkling shiny blocks (`#minecraft:gold_ores`, `#minecraft:diamond_ores`, `#minecraft:emerald_ores`, `minecraft:amethyst_cluster`, plus custom IDs/tags), sparkling worn armor on nearby living entities (golden and diamond sets, plus custom IDs/tags), and ambient + local-player sprint soul wisps on `#minecraft:wither_summon_base_blocks`.
- **Native 4-tab config screen & `/visuality` command:** Built with `kit_vanilla` (`General`, `Hit`, `Armor`, `Blocks`), persisted to `config/visuality.bcfg`, with all 12 upstream translations.
  - `/visuality` or `/visuality config` opens the config screen.
  - `/visuality status` prints live pool counts and active toggles.
  - `/visuality toggle <slime|charge|soul|water|waterColored|hit|armor|blocks>` toggles an option and saves.
  - `/visuality reload` and `/visuality reset` reload or restore upstream defaults.

## Pending Marrow Core Primitives

See `PARITY.md` for the full row-by-row breakdown. Pending live wiring (pure trigger rules are already implemented and unit-tested):

- `Options.particles()` (`ALL`/`DECREASED`/`MINIMAL`) and `Minecraft.isPaused()` reads.
- Client-side `ClientLevel.addParticle` spawn opcode (for user-configured external `hitParticleEntries`) and `TBL_PARTICLE` orientation/sprite/fade flags.
- Client-side entity hurt/damage event with attacker and main-hand `ATTACK_DAMAGE` modifier read.
- Client-side entity flags/metadata (`isBaby`, `Creeper.isPowered`, `isInLiquid`, `isUnderWater`, `Chicken` variant, `AbstractCubeMob.getSize`).
- Client-side vanilla particle suppression/intercept (replacing `minecraft:item_slime` in `AbstractCubeMob.tick`).
- Biome precipitation/temperature (`getPrecipitationAt`, `warmEnoughToRain`), `MOTION_BLOCKING` heightmap, `sea_level`, and blended `BiomeColors.getAverageWaterColor`.
- `ABI_CAP_RENDER` propagation in `compute_active_caps` so `Gpu.camera_state().camera_type` reports third-person for local-player shiny armor.

## License

MIT. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.