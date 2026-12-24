# Changelog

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
- Release metadata for the upcoming in-app auto-updater: `version.json` installed marker in the zip, `latest.json` update feed and `SHA256SUMS.txt`.

### Downloads

- `Borderlands-2-Save-Editor-v1.0.0-beta-win64.zip` — full package (`BL2 Save Editor.exe`, `version.json`, `README.md`, `LICENSE`).
- `Borderlands-2-Save-Editor-v1.0.0-beta-win64.exe` — same executable as a direct download.
- `latest.json`, `SHA256SUMS.txt` — update feed and checksums.

### Notes

- The executable is unsigned; Windows SmartScreen may ask for confirmation on first launch.
- This beta does not auto-update itself. It is the update baseline that the next release's auto-updater will detect (`1.0.0-beta` → newer).
- Personal and educational use only — see [LICENSE](LICENSE).
