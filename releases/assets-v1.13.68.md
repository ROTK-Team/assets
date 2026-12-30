# Assets 1.13.68 — cosmetic wave 45

Release this pack together with the server that serves wave 45: the new items, the shader groups and the client models are read from both sides.

New cosmetics (batch 18, granted by staff only):

- Team sets: TKS, OYes, PEAK Clan, Team Denmark, FatCock Esports, and the Rezah tee.
- Garments: Candycane, Frostbite and Hizzy, Grey glasses, Grey skull bandana, White paisley bandana, Christmas helmet, Rasta Beanie.
- Weapons: TKS and Stars pump shotguns, OYes AR-15, Candyland AK-47.
- Eight ATV skins.
- Two player skins, not from the batch: Promisebest AR-15 (animated flames behind a still gold dragon) and FanGeFpsA Parachute.

Existing skins redrawn in place (owners get the new version):

- Apocalypse AK-47: new mesh and textures; the retail lava layer is gone and embers rise from the weapon instead.
- Dread Pirate and Pirate Skull AK-47, Kraken AR-15, Wildstyle, Rasta and Hotshot pump shotguns.
- Thirteen retail ATV skins (textures and icons).

ATV mesh (`Vehicle_Common_ATV01_LOD0` to `LOD3`, in `assets_x64_0`): the retail mesh repeats its texture over several UV tiles and a skin only covers the first, so the ATV skins painted the left racks and left the body blue. `tools/fold-atv-uv0.py` brings every part back to the first tile; the shape does not change.

`data_x64_0.pack2/fxd/` is new: the two ember particle files of the Apocalypse AK-47. The six textures they name ship under the names the particle files contain.

## Changed assets

- `assets_x64_0` -> `assets_x64_0.payload` (1,328,782,036 bytes, sha256 `0165f5563f2493c0120dbae92af10bbb3a9385c73408816cde495863ff94ccad`)
  - `Resources/Assets/assets_x64_0.pack2`: 3 changed, 4 added
    - changed: `gfx/hudr/HudReticleWindow.gfx`, `xml/acto/ActorCompositeEffectDefinitions.xml`, `xml/acto/ActorSockets.xml`
    - added: `dme/vehi/Vehicle_Common_ATV01_LOD0.dme`, `dme/vehi/Vehicle_Common_ATV01_LOD1.dme`, `dme/vehi/Vehicle_Common_ATV01_LOD2.dme`, `dme/vehi/Vehicle_Common_ATV01_LOD3.dme`
- `assets_x64_1` -> `assets_x64_1.payload` (128,078,431 bytes, sha256 `1d3bd28f9bb68afeb3633a9a7c209f502afb8c7182b9e1d963abd398e901c930`)
  - `Resources/Assets/assets_x64_1.pack2`: 2 changed
    - changed: `gfx/hudr/HudReticleWindow.gfx`, `xml/acto/ActorSockets.xml`
- `data_x64_0` -> `data_x64_0.payload` (523,757,170 bytes, sha256 `1a361b1c7e4408d04dff80e743433a5250fd994b0c8e9f3b8ce6a2ddd6b3b6e5`)
  - `Resources/Assets/data_x64_0.pack2`: 19 changed, 219 added
    - changed: `txt/AcctItemConversionGroupMappings.txt`, `txt/AcctItemConversionInputItems.txt`, `txt/AcctItemConversions.txt`, `txt/ClientItemDefinitions.txt`, `txt/FirstPersonAttachments.txt`, `txt/ImageSetMappings.txt`, `txt/ImageSets.txt`, `txt/Images.txt`, `txt/ItemClassMappings.txt`, `txt/ItemDatasheetPropertyMap.txt`, `txt/ItemIdUseOptionGroupId.txt`, `txt/ItemSourceLookup.txt`, `txt/Models.txt`, `txt/PropertySetMapping.txt`, `txt/VehicleSkinMods.txt`, `xml/ActorCompositeEffectDefinitions.xml`, `xml/ActorFxDefinitions.xml`, `xml/ActorModelMaterialDefinitions.xml`, `xml/ActorSockets.xml`
    - added: `adr/SurvivorFemale_Chest_Hoodie_Down_Tintable_KotkTks.adr`, `adr/SurvivorFemale_Chest_Hoodie_Up_Tintable_KotkTks.adr`, `adr/SurvivorMale_Chest_Hoodie_Down_Tintable_KotkTks.adr`, `adr/SurvivorMale_Chest_Hoodie_Up_Tintable_KotkTks.adr`, `adr/Weapons_AK47_KotkApocalypse.adr`, `adr/Weapons_AK47_KotkApocalypse_3P.adr`, `adr/Weapons_AK47_KotkCandyland.adr`, `adr/Weapons_AK47_KotkCandyland_3P.adr`, `adr/Weapons_AR15_KotkOYes.adr`, `adr/Weapons_AR15_KotkOYes_3P.adr`, `adr/Weapons_AR15_KotkPromisebest.adr`, `adr/Weapons_AR15_KotkPromisebest_3P.adr`, `adr/Weapons_RiotShotgun_KotkStars.adr`, `adr/Weapons_RiotShotgun_KotkStars_3P.adr`, `adr/Weapons_RiotShotgun_KotkTks.adr`, `adr/Weapons_RiotShotgun_KotkTks_3P.adr`, `dds/287.dds`, `dds/AtvKotk_AnarchySkull_DT.dds`, `dds/AtvKotk_BackSpatter_DT.dds`, `dds/AtvKotk_BarbedMotocross_DT.dds`, `dds/AtvKotk_BlueSplatter_DT.dds`, `dds/AtvKotk_Camo_DT.dds`, `dds/AtvKotk_ClassicGreen_DT.dds`, `dds/AtvKotk_Daybreak_DT.dds`, `dds/AtvKotk_DeepBlue_DT.dds`, `dds/AtvKotk_Dex_DT.dds`, `dds/AtvKotk_FireHazard_DT.dds`, `dds/AtvKotk_GoldenOrange_DT.dds`, `dds/AtvKotk_Graphite_DT.dds`, `dds/AtvKotk_Mayhem_DT.dds`, `dds/AtvKotk_MintandCharcoal_DT.dds`, `dds/AtvKotk_Patriot_DT.dds`, `dds/AtvKotk_Purple_DT.dds`, `dds/AtvKotk_RubyRed_DT.dds`, `dds/AtvKotk_Snowstalker_DT.dds`, `dds/AtvKotk_TigerStripe_DT.dds`, `dds/AtvKotk_Toxic_DT.dds`, `dds/AtvKotk_Wildstyle_DT.dds`, `dds/BackpackKotk_FatCockEsportsBackpack_DT.dds`, `dds/BackpackKotk_OYesBackpack_DT.dds` and 179 more
- `locale_rotk` -> `locale_rotk.payload` (5,129,682 bytes, sha256 `c4ed89712c32109b54df6e99ae8ad6400519df89b92bbf10d40cfda57d859ff1`)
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
- `cz_death_ui` -> `cz_death_ui.payload` (42,008,849 bytes, sha256 `d7facbcecea6e63b4cc1c30a870b74168f83176b38e1af02f06ae44346eaf387`)
  - `Resources/Assets/ui_x64_3.pack2`: 1 changed
    - changed: `gfx/HudReticleWindow.gfx`
