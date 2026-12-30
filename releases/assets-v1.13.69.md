# Assets 1.13.69 — AR-15 first-person sights

The AR-15 now aims where its sights point. ROTK draws the classic M16A4 in place of the retail AR-15, but the first-person animations aim along the retail sights, 2 cm lower, so every AR-15 was off when aiming.

- `assets_x64_0`: new `Weapons_M16A4_LOD0.dme`, the skin designer's corrected mesh (lowered 2.24 cm, pitched 0.22 degrees). It covers the AR-15 without a skin and every skin that uses the base mesh.
- `data_x64_0`: the eleven skin meshes (AyeZee, COA, Nexus Fade, OYes, Promisebest, RizaaR, Scarlet Clouds, Shooting Stars, Soulfire, Staff and the shared Print mesh) get the same positions. Their textures and effects do not change.

Only the first-person view changes: the third-person and ground models keep their meshes. No server change is needed.

A new AR-15 skin with its own mesh is built from the stock geometry: run `tools/align-m16a4-first-person.py` on it, `tests/test_m16a4_first_person.py` fails until then.

## Changed assets

- `assets_x64_0` -> `assets_x64_0.payload` (1,329,261,063 bytes, sha256 `372b5f93bc986eb7ba711a439328c50b638c1b4cb971eacbb4bef0b45ee4d51a`)
  - `Resources/Assets/assets_x64_0.pack2`: 1 added
    - added: `dme/weap/Weapons_M16A4_LOD0.dme`
- `data_x64_0` -> `data_x64_0.payload` (523,982,289 bytes, sha256 `55a5fed090f36e9f959a54759a44d691062e004b60a76f1ba03615ff769765f3`)
  - `Resources/Assets/data_x64_0.pack2`: 11 changed
    - changed: `dme/Weapons_M16A4_KotkAyeZee_LOD0.dme`, `dme/Weapons_M16A4_KotkCoa_LOD0.dme`, `dme/Weapons_M16A4_KotkNexusFade_LOD0.dme`, `dme/Weapons_M16A4_KotkOYes_LOD0.dme`, `dme/Weapons_M16A4_KotkPromisebest_LOD0.dme`, `dme/Weapons_M16A4_KotkRizaar_LOD0.dme`, `dme/Weapons_M16A4_KotkScarlet_LOD0.dme`, `dme/Weapons_M16A4_KotkShootingStars_LOD0.dme`, `dme/Weapons_M16A4_KotkSoulfire_LOD0.dme`, `dme/Weapons_M16A4_KotkStaff_LOD0.dme`, `dme/Weapons_M16A4_KotkUv0_LOD0.dme`
