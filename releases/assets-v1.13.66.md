# Assets 1.13.66 — wave 44 cosmetics + ROTK Season 3 Crate

Wave 44: 67 new account skins (account items 9786–9920) and the **ROTK Season 3 Crate** (9921, 95 rewards). `data_x64_0` (tables, textures, client models), the 11 locales, and `HudReticleWindow.gfx` in `assets_x64_0`, `assets_x64_1` and `ui_x64_3` change. The `.gfx` change gives the 6 new firearms their crosshair family (AR-15 9787 / 9828 / 9842, pump 9820 / 9892, M24 9818).

## New skins

| Set | Items | Rarity | How players get it |
|---|---|---|---|
| Gold Showdown ROTK AR-15 | 9786 | 8 | staff grant |
| ROTK Staff AR-15 | 9827 | 8 | staff grant |
| Craaze Koi (hoodie, pants, backpack) | 9788–9792 | 0 | staff grant |
| Batch 13 (Comic Pants, CodRush Tee, ROTK Jeans, 4 satchels, Property Hoodie, Harley Tee/Shorts, ROTK Syndic Tee, Unicorn M24/Pump, ROTK Club Tee/Pants, Wavy Fingerless Gloves) | 9794–9825 | 5–12 | Season 3 crate |
| ASG Clan (hoodie, pants, backpack) | 9829–9833 | 0 | staff grant |
| COA Tournament (hoodie, pants, backpack, AR-15), glossy logos | 9835–9841 | 0 | staff grant |
| ThomasHD (tee, pants, backpack) | 9843–9847 | 0 | staff grant |
| 9 bandanas + 10 neck warmers | 9849–9885 | 7 / 6 | Season 3 crate |
| Winterlines / Mint Backpack, Dragonz Pump Shotgun, Eternal Bloom Skull Mask, Bad Dog Tee, Snow Tank Top | 9887–9897 | 0 | staff grant |
| Black / Gray / Indigo / Olive / Sand Carpenter Jeans, Graffiti Denim Jeans | 9899–9907, 9911 | 6–8 | Season 3 crate |
| Festive Denim Jeans | 9909 | 0 | staff grant |
| S2 Showdown (Tactical Helmet, Hoodie, Pants, Satchel), glossy logos | 9913–9919 | 0 | staff grant |

## Client-side notes

- **New client models** clone stock geometry and only change material names (glossy `_S` maps, split maps), except:
  - Wavy Fingerless Gloves uses the `glovesFingerlessPrint` print model with animated effect 1390;
  - the ROTK Staff AR-15 has its own side-planar UVs.
- **Snow Tank Top:** male and female share one 2048x1024 decal. The tank top model moves UV0 and UV1 to its half, because the garment decal reads UV0. Its stock maps are split the same way (`TankTopKotkSplit_*`).
- **COA Tournament Hoodie / Pants:** decals ship at 2048 with the high-quality BC encoder (no smeared dots).
- **Carpenter / Denim jeans:** all 7 share one denim `_S` (`PantsKotk_CarpenterJeans_S.dds`).
- **Existing items:**
  - COA front logo moved;
  - Nexus Backpack re-laid (pocket logo clear of the seam);
  - Dragon Street Pants (6214) selectable on PC.
- **Rarity changes on existing items:** Viking Bone Gloves and Pleasant Valley Eagle 0 → 6, Pink MotoCross Helmet 7 → 8, retail 3053 / 3300 / 6406 8 → 7, 7545 8 → 6.

## Release order

This release pairs with the server release that adds wave 44 (ROTK-Team/returnoftheking, migrations 0246 / 0247). Publish this release and its feed first, then tag the server.

## Changed assets

- `assets_x64_0` -> `assets_x64_0.payload` (1,328,394,734 bytes, sha256 `db811e145cb8200407acca3f704e75e37c11a20e3cc977800b517c0126d8ca57`)
  - `Resources/Assets/assets_x64_0.pack2`: 2 changed
    - changed: `gfx/hudr/HudReticleWindow.gfx`, `xml/acto/ActorSockets.xml`
- `assets_x64_1` -> `assets_x64_1.payload` (128,078,418 bytes, sha256 `111989da343bc6edc806e9326a7a5a35b0ad017d09c8fe24af048ab12a79756c`)
  - `Resources/Assets/assets_x64_1.pack2`: 2 changed
    - changed: `gfx/hudr/HudReticleWindow.gfx`, `xml/acto/ActorSockets.xml`
- `data_x64_0` -> `data_x64_0.payload` (432,731,451 bytes, sha256 `2f22ce12765e0e0c304f853a60c0479da6803b212f93d81dccb6a44569eda314`)
  - `Resources/Assets/data_x64_0.pack2`: 18 changed, 318 added
    - changed: `dds/BackpackKotk_Nexus_DT.dds`, `txt/AcctItemConversionGroupMappings.txt`, `txt/AcctItemConversionInputItems.txt`, `txt/AcctItemConversions.txt`, `txt/ClientItemDefinitions.txt`, `txt/EmoteAnimations.txt`, `txt/FirstPersonAttachments.txt`, `txt/ImageSetMappings.txt`, `txt/ImageSets.txt`, `txt/Images.txt`, `txt/ItemClassMappings.txt`, `txt/ItemDatasheetPropertyMap.txt`, `txt/ItemIdUseOptionGroupId.txt`, `txt/ItemSourceLookup.txt`, `txt/Models.txt`, `txt/PropertySetMapping.txt`, `xml/ActorModelMaterialDefinitions.xml`, `xml/ActorSockets.xml`
    - added: `adr/SurvivorFemale_Back_Backpack_ProMilitary_KotkCoa.adr`, `adr/SurvivorFemale_Back_Backpack_ProMilitary_KotkThd.adr`, `adr/SurvivorFemale_Back_Satchel_Western_KotkS2Sd.adr`, `adr/SurvivorFemale_Chest_Hoodie_Down_Tintable_KotkCoa.adr`, `adr/SurvivorFemale_Chest_Hoodie_Down_Tintable_KotkS2Sd.adr`, `adr/SurvivorFemale_Chest_Hoodie_Up_Tintable_KotkCoa.adr`, `adr/SurvivorFemale_Chest_Hoodie_Up_Tintable_KotkS2Sd.adr`, `adr/SurvivorFemale_Chest_Shirt_TankTop_KotkSplit.adr`, `adr/SurvivorFemale_Chest_Shirt_TintTshirt_KotkThd.adr`, `adr/SurvivorFemale_Hands_Gloves_Fingerless_KotkPrint.adr`, `adr/SurvivorFemale_Head_Helmet_TacticalGoggles_KotkS2Sd.adr`, `adr/SurvivorFemale_Legs_Pants_Warmups_KotkCoa.adr`, `adr/SurvivorFemale_Legs_Pants_Warmups_KotkJeans.adr`, `adr/SurvivorFemale_Legs_Pants_Warmups_KotkS2Sd.adr`, `adr/SurvivorFemale_Legs_Pants_Warmups_KotkThd.adr`, `adr/SurvivorMale_Back_Backpack_ProMilitary_KotkCoa.adr`, `adr/SurvivorMale_Back_Backpack_ProMilitary_KotkThd.adr`, `adr/SurvivorMale_Back_Satchel_Western_KotkS2Sd.adr`, `adr/SurvivorMale_Chest_Hoodie_Down_Tintable_KotkCoa.adr`, `adr/SurvivorMale_Chest_Hoodie_Down_Tintable_KotkS2Sd.adr`, `adr/SurvivorMale_Chest_Hoodie_Up_Tintable_KotkCoa.adr`, `adr/SurvivorMale_Chest_Hoodie_Up_Tintable_KotkS2Sd.adr`, `adr/SurvivorMale_Chest_Shirt_TankTop_KotkSplit.adr`, `adr/SurvivorMale_Chest_Shirt_TintTshirt_KotkThd.adr`, `adr/SurvivorMale_Hands_Gloves_Fingerless_KotkPrint.adr`, `adr/SurvivorMale_Head_Helmet_TacticalGoggles_KotkS2Sd.adr`, `adr/SurvivorMale_Legs_Pants_Warmups_KotkCoa.adr`, `adr/SurvivorMale_Legs_Pants_Warmups_KotkJeans.adr`, `adr/SurvivorMale_Legs_Pants_Warmups_KotkS2Sd.adr`, `adr/SurvivorMale_Legs_Pants_Warmups_KotkThd.adr`, `adr/Weapons_AR15_KotkCoa.adr`, `adr/Weapons_AR15_KotkCoa_3P.adr`, `adr/Weapons_AR15_KotkStaff.adr`, `adr/Weapons_AR15_KotkStaff_3P.adr`, `dds/BackpackKotk_AsgClanBackpack_DT.dds`, `dds/BackpackKotk_CoaTournamentBackpack_DT.dds`, `dds/BackpackKotk_CoaTournament_S.dds`, `dds/BackpackKotk_CraazeKoiBackpack_DT.dds`, `dds/BackpackKotk_MintBackpack_DT.dds`, `dds/BackpackKotk_ThomasHDBackpack_DT.dds` and 278 more
- `locale_rotk` -> `locale_rotk.payload` (5,119,199 bytes, sha256 `abf7b79494b302b75e5b6e848dede584e71565c3b993dbcef0f690e457d7df2e`)
  - `Locale/de_de_data.dat`: changed
  - `Locale/de_de_data.dir`: changed
  - `Locale/en_us_data.dat`: changed
  - `Locale/en_us_data.dir`: changed
  - `Locale/es_es_data.dat`: changed
  - `Locale/es_es_data.dir`: changed
  - `Locale/fr_fr_data.dat`: changed
  - `Locale/fr_fr_data.dir`: changed
  - `Locale/ja_jp_data.dat`: changed
  - `Locale/ja_jp_data.dir`: changed
  - `Locale/ko_kr_data.dat`: changed
  - `Locale/ko_kr_data.dir`: changed
  - `Locale/pt_br_data.dat`: changed
  - `Locale/pt_br_data.dir`: changed
  - `Locale/ru_ru_data.dat`: changed
  - `Locale/ru_ru_data.dir`: changed
  - `Locale/th_th_data.dat`: changed
  - `Locale/th_th_data.dir`: changed
  - `Locale/tr_tr_data.dat`: changed
  - `Locale/tr_tr_data.dir`: changed
  - `Locale/zh_cn_data.dat`: changed
  - `Locale/zh_cn_data.dir`: changed
- `cz_death_ui` -> `cz_death_ui.payload` (42,008,760 bytes, sha256 `9587ca9f0c1a5564a97b5714d949d46c4ffcfc872296ed130315f62f29fcaabb`)
  - `Resources/Assets/ui_x64_3.pack2`: 1 changed
    - changed: `gfx/HudReticleWindow.gfx`
