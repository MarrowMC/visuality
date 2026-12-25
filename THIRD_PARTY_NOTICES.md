# Third-Party Notices

This repository is an **unofficial Marrow port** of **Visuality** in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with PinkGoosik (Alexey Belyaev) or Mojang Studios.

## Upstream Project

- **Name:** Visuality
- **Author:** PinkGoosik (Alexey Belyaev)
- **Repository:** https://github.com/PinkGoosik/visuality
- **Branch / Tag:** `26.4` / `0.8.0+26.4`
- **Pinned Commit SHA:** `157eac62388ca5d8b6212e347a13ef12b9ac795e` (2026-12-10)
- **License:** MIT (`Copyright (c) 2021 Alexey Belyaev`)
- **License Blob SHA:** `98b5446b6ea6296f63b132811d74a004efa3546b` (copied verbatim to `LICENSE-UPSTREAM`)
- **Nested License Audit:** No nested `LICENSE*`, `COPYING*`, `NOTICE*`, or `CREDITS*` files exist in the upstream tree. All 12 language files, 13 particle descriptor JSONs, `icon.png`, and 25 retained particle PNGs are covered by the root MIT license.

## Retained Upstream MIT Assets

- `assets/visuality/icon.png` (512x512)
- `assets/visuality/lang/*.json` (12 locales: `de_de`, `en_us`, `es_ar`, `es_es`, `es_mx`, `fr_fr`, `pl_pl`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn`, `zh_tw`)
- `assets/visuality/particles/*.json` (13 descriptors)
- `assets/visuality/textures/particle/` (25 original MIT PNGs):
  - `big_slime_blob_0.png` .. `big_slime_blob_2.png` (12x12)
  - `bone.png`, `wither_bone.png`, `emerald.png`, `empty.png` (8x8)
  - `feather.png`, `cold_feather.png`, `warm_feather.png` (8x8)
  - `charge_0.png` .. `charge_3.png` (8x8)
  - `sparkle_0.png` .. `sparkle_5.png` (8x8)
  - `water_circle_0.png` .. `water_circle_4.png` (16x16; pure 1 px geometric rings)

## Excluded Upstream Files and Clean-Room Replacements

1. **`assets/visuality/textures/particle/soul_0.png` .. `soul_10.png` (EXCLUDED and replaced):**
   - Although none of the 37 upstream PNGs matched any of the 3,864 vanilla Minecraft `26.4.1` textures by exact SHA-256, an alpha-mask audit showed that upstream `soul_1.png` .. `soul_10.png` have an identical `256/256` (`IoU = 1.000`) non-zero pixel mask to Mojang's `assets/minecraft/textures/particle/soul_1.png` .. `soul_10.png` (and `soul_0.png` matches `251/256`, `IoU = 0.891`), indicating a brown recolor of vanilla art.
   - All 11 upstream `soul_*.png` files were **excluded**. They are replaced in this repository by 11 original, clean-room 16x16 MIT soul-wisp sprites authored by MarrowMC (also packed into `atlas.blood`).
2. **Build tooling and bundled JARs (EXCLUDED):**
   - `libs/basic-math-0.6.1.jar`, `libs/cloth-config-fabric-21.11.151-fabric.jar`, `libs/modmenu-17.0.0-alpha.1.jar`, `gradle/`, `gradlew`, `gradlew.bat`, `build.gradle`, `settings.gradle`, `fabric.mod.json`, and `visuality.mixins.json` were not copied or executed.
3. **Code:**
   - All `.blood` source files are clean-room implementations written from scratch for Marrow (`side: .Client`, zero Fabric, Cloth Config, Mod Menu, or Mixin dependencies).