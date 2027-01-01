# Changelog

## v1.0.2-beta — 2027-01-01

Feature beta adding built-in 3D previews plus viewer stability fixes on top of v1.0.1-beta.

### Added

- **3D equipment previews.** The Equipment tab now renders a rotatable 3D viewport: your Vault Hunter appears by default, and clicking an equipped weapon, shield, grenade mod, class mod or relic switches the viewport to that item. The ‹ › arrows cycle through equipped gear and **Back to Character** returns to the avatar.
- **3D inventory preview cards.** Clicking an inventory or bank item opens a 3D preview card next to its stats, driven by the item's category, manufacturer, rarity, element and parts.
- **Stylized in-app models.** The preview models are generated procedurally inside the editor (built in, no downloads, no extracted game assets); rarity, element and manufacturer accents follow the editor's rarity colors.

### Fixed

- **Stale 3D model loads.** Rapidly switching items, or closing and reopening a preview, could let an older model load finish late and replace the current one; superseded loads are now discarded and their GPU resources disposed.
- **Preview startup timing.** Choosing another item or closing the preview while it was still starting could leave an orphaned preview viewer behind; the pending initialization is now cancelled.
- **Class Mod previews** now render reliably even when the preview is opened without a character-class context.
- **Sidebar save previews** (class, level, name) now refresh after edits — changing a character and reloading the list shows the updated info instead of the stale cached preview.
- Includes all v1.0.1-beta fixes (rarity colors across the full balance chain, recalculated Add Weapon / Add Item pickers, Eridium clamped to 500).

### Changed

- `version.json`, `latest.json` and `SHA256SUMS.txt` now point at `v1.0.2-beta`; `v1.0.0-beta` remains the update baseline. This beta still updates manually — the in-app auto-updater ships in a later build.

### Downloads

- `Borderlands-2-Save-Editor-v1.0.2-beta-win64.exe` — the standalone executable (no zip archive).
- `version.json` — installed-version marker; keep it beside the exe.
- `latest.json`, `SHA256SUMS.txt` — update feed and checksums.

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
