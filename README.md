# Visuality (Unofficial Marrow Port)

An **unofficial Marrow port** of [PinkGoosik/visuality](https://github.com/PinkGoosik/visuality) (`0.8.0+26.4`, MIT) written from scratch in Blood for standalone vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with PinkGoosik (Alexey Belyaev) or Mojang Studios.

![Visuality on standalone Minecraft 26.4.1](docs/cover.webp)

## Features

- **Pure client-side (`side: .Client`):** Works in singleplayer and on unmodified vanilla servers with zero `WorldWrite` capability.
- **Sparkling blocks and armor:** Fullbright `visuality:sparkle` glints on exposed faces of shiny blocks (`#minecraft:gold_ores`, `#minecraft:diamond_ores`, `#minecraft:emerald_ores`, `minecraft:amethyst_cluster`, plus custom IDs and `#tags`) and on living entities wearing shiny armor (golden and diamond sets, plus custom IDs and `#tags`). Skips baby zombies and hides sparkles on your own player in first-person while showing them in third-person (`F5`).
- **Entity hit particles:** Bursts `bone` (skeleton, skeleton horse, stray), `wither_bone` (wither skeleton), `emerald` (villager, zombie villager), and variant-matched `feather` / `cold_feather` / `warm_feather` (temperate, cold, and warm chickens) when struck by a living attacker, scaled by the weapon's `minecraft:attack_damage` modifier with a 10-tick per-entity cooldown. Custom `entity/particle` entries can also spawn vanilla or modded `SimpleParticleType`s (such as `minecraft:cow/minecraft:heart`).
- **Slime landing blobs:** Replaces vanilla `minecraft:item_slime` landing bursts from `minecraft:slime` with size-matched `small_slime_blob`, `medium_slime_blob`, and `big_slime_blob` particles while leaving `/particle minecraft:item_slime`, slime blocks, and magma cubes untouched.
- **Charged creeper sparks:** Blinking `visuality:charge` sparks around powered creepers.
- **Soul wisps:** Rising `visuality:soul` wisps from `#minecraft:wither_summon_base_blocks` (soul sand and soul soil) both ambiently and while entities sprint across them, using 11 original clean-room MIT sprites (see `THIRD_PARTY_NOTICES.md`).
- **Rain water circles:** Flat horizontal `visuality:water_circle` ripples on open, full-level Overworld water surfaces during rain, tinted with blended biome water color (optional). Automatically skipped under roofs, underwater, and in dry or snowy biomes.
- **Vanilla settings & reload:** Respects `Options.particles()` (`ALL`, `DECREASED`, `MINIMAL`), the 32-block particle limiter, `Minecraft.isPaused()`, and `F3+T` resource-pack reloads (including native-size PNG overrides under `assets/visuality/textures/particle/`).
- **Zero-allocation hot path:** Pre-allocated 2,048-particle pool (`256` spawns/tick cap), back-to-front sorting, and a single 128x128 nearest-neighbor RGBA8 atlas released cleanly on shutdown.
- **Native config screen, Mod Menu & `/visuality`:** 4-tab `kit_vanilla` config screen (`General`, `Hit`, `Armor`, `Blocks`) persisted to `config/visuality.bcfg`, `MCAT` Mod Menu integration (`has_config_screen: true`), all 12 upstream translations, and Brigadier-completed client commands:
  - `/visuality` or `/visuality config` opens the config screen.
  - `/visuality status` prints live pool and per-family spawn counters.
  - `/visuality toggle <slime|charge|soul|water|waterColored|hit|armor|blocks>` toggles an option and saves.
  - `/visuality reload` and `/visuality reset` reload or restore upstream defaults.

## License & Attribution

MIT. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`. Full feature-by-feature parity is tracked in `PARITY.md`.