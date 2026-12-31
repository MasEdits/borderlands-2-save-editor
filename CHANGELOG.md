# Changelog

## v1.0.1-beta — 2026-12-31

Maintenance beta fixing two tester-reported issues.

### Fixed

- **Weapon and item rarity colors.** Rarity is now resolved from the full balance chain plus the item's parts, covering base-grade inheritance, Alien barrels, E-Tech, Seraph, Pearlescent, Effervescent and named Legendary overrides (Norfleet, Longbow). Blue uniques such as Grog Nozzle, Sand Hawk, Pimpernel, Lady Fist, Hydra, Twister and The Hive no longer show the wrong tier; World Burn and Mouthwash show Effervescent pink, Sawbar and Bekah show Pearlescent cyan, and PRAZMA CANON and other E-Tech weapons show E-Tech magenta.
- **Add Weapon / Add Item database pickers.** All rows (4,345 weapons / 1,265 items) were recalculated with the same rarity resolver. The rarity filter now lists Common, Uncommon, Rare, Very Rare, E-Tech, Legendary, Pearlescent, Seraph and Effervescent (plus Misc for items), with matching badges and colors; the misleading Unique option was removed.
- **Eridium modifier.** Edits are clamped to the in-game cap of 500 (stored as the 99 base plus overflow in expansion savedata) and the Eridium field shows a 500 maximum with a tooltip. Existing saves holding more than 500 Eridium still load as-is and are preserved on unrelated edits.

### Changed

- `version.json`, `latest.json` and `SHA256SUMS.txt` now point at `v1.0.1-beta`; `v1.0.0-beta` remains the update baseline. This beta still updates manually — the in-app auto-updater ships in a later build.

### Downloads

- `Borderlands-2-Save-Editor-v1.0.1-beta-win64.exe` — the standalone executable (no zip archive).
- `version.json` — installed-version marker; keep it beside the exe.
- `latest.json`, `SHA256SUMS.txt` — update feed and checksums.

## v1.0.0-beta — 2026-12-24

First beta release of the standalone Windows editor.

### Highlights

- Single-file Windows editor for Borderlands 2 saves and account profiles — no Python, no installer.
- Character progression: level, XP, skill points, OP level, currencies (money, Eridium, Seraph Crystals, Torgue Tokens, golden keys), backpack and bank sizes, name, head, skin and colors.
- Account profile: golden keys, Badass Rank, Badass Tokens, every Badass stat and unlock-all customizations.
- Skill trees for all six Vault Hunters with tier/rank validation, one-click respec and **MAX SKILLS**.
- Inventory, bank and weapons: rarity-colored gear browser, all 11 weapon parts with live stat estimates, item level editing, duplicate/delete and a built-in item database.
- Gibbed `BL2(...)` code import/preview and export for items or full inventories.
- Missions, Fast Travel, challenges, vehicle skins, General/Raw save data and cross-save imports.
- Xbox cloud saves through the signed-in Xbox app: pull cloud slots into the local library, replace an existing slot (backed up locally first) or create the next free slot.
- Safety rails: game-running write lock, atomic local writes with rotating backups, timestamped cloud backups that are never overwritten.
- Release metadata for the upcoming in-app auto-updater: `version.json` installed marker to keep beside the exe, `latest.json` update feed and `SHA256SUMS.txt`.

### Downloads

- `Borderlands-2-Save-Editor-v1.0.0-beta-win64.exe` — the standalone executable (no zip archive).
- `version.json` — installed-version marker; keep it beside the exe.
- `latest.json`, `SHA256SUMS.txt` — update feed and checksums.

### Notes

- The executable is unsigned; Windows SmartScreen may ask for confirmation on first launch.
- This beta does not auto-update itself. It is the update baseline that the next release's auto-updater will detect (`1.0.0-beta` → newer).
- Personal and educational use only — see [LICENSE](LICENSE).
