# Assets 1.13.67 — Neko-chan AK-47 fix

The Neko-chan AK-47 skin (account item 6138) can now be picked in the in-game Customize menu. Until now it could only be selected on the website.

Two retail data errors are corrected in `data_x64_0`:

- `ClientItemDefinitions.txt`: item 6138 had `FLAG_HIDE_ON_CLIENT` set, so the menu hid it. No other weapon skin carries that flag; it is now 0.
- `AcctItemConversionInputItems.txt` row 1592: the AK-47 input group 27 listed the account item 6138 instead of its world weapon 6137 (the reward of conversion 1285). It now lists 6137, like every other AK-47 skin lists its own weapon.

The matching server fix (the server took 6137 for a non-AK and refused picked-up AKs for players with the skin selected) ships with server 1.5.41. Release this pack together with that server: with the old server, a player who picks the skin in game hits the pickup bug again.

## Changed assets

- `data_x64_0` -> `data_x64_0.payload` (432,731,383 bytes, sha256 `7cea2de2b7be491950a50f3b3f816f6c51d67659c3115a281fd090fc684e3f1d`)
  - `Resources/Assets/data_x64_0.pack2`: 2 changed
    - changed: `txt/AcctItemConversionInputItems.txt`, `txt/ClientItemDefinitions.txt`
