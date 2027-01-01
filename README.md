<div align="center">

<img src="assets/images/banner.png" alt="Borderlands 2 Save Editor — Vault Workbench" width="100%">

<br>

<a href="https://github.com/MasEdits/borderlands-2-save-editor/releases/tag/v1.0.2-beta"><img src="assets/images/badges/download-windows.svg" alt="Download for Windows" height="30"></a> <img src="assets/images/badges/version.svg" alt="Version 1.0.2 Beta, x64" height="30"> <img src="assets/images/badges/no-python.svg" alt="No Python required" height="30"> <a href="LICENSE"><img src="assets/images/badges/license.svg" alt="License: personal and educational use" height="30"></a>

<br>
<br>

### Your Vault Hunter. Your rules.

A standalone Windows editor for **Borderlands 2** saves and account profiles. Tune characters, skills, weapons and OP levels, import Gibbed codes, and manage Xbox cloud saves — with a local backup before every upload. **No Python required.**

<a href="#features"><b>Features</b></a> &nbsp;·&nbsp; <a href="#screenshots"><b>Screenshots</b></a> &nbsp;·&nbsp; <a href="#install"><b>Install</b></a> &nbsp;·&nbsp; <a href="#automatic-updates"><b>Updates</b></a> &nbsp;·&nbsp; <a href="#requirements"><b>Requirements</b></a> &nbsp;·&nbsp; <a href="#faq"><b>FAQ</b></a> &nbsp;·&nbsp; <a href="https://github.com/MasEdits/borderlands-2-save-editor/releases/tag/v1.0.2-beta"><b>Download</b></a>

<br>

<sub>Current release: <b>v1.0.2-beta</b> (beta) · Windows 10/11 x64</sub>

</div>

## Features

**One workbench. Every stat.**

- **Character & progression** — Edit level, XP, skill points, OP level, all currencies (money, Eridium, Seraph Crystals, Torgue Tokens, golden keys), backpack and bank sizes, plus name, head, skin and three-zone color customization.
- **Account profile** — Open the account-wide profile from the sidebar to edit golden keys, Badass Rank, Badass Tokens and every Badass stat, then unlock all customizations in a click.
- **Skill trees for all six Vault Hunters** — Full per-class trees with tier and rank validation, live point counters, one-click respec and **MAX SKILLS** for every class.
- **Inventory, bank & weapons** — Browse rarity-colored weapons, shields, grenades, class mods and relics. Edit all 11 weapon parts with live stat estimates, change item level, duplicate or delete gear, and add items from the built-in database.
- **3D previews** — The Equipment tab renders your Vault Hunter and every equipped weapon, shield, grenade mod, class mod and relic in a rotatable 3D viewport, and clicking an inventory or bank item opens a 3D preview card. Models are stylized and generated in-app — nothing to download.
- **Gibbed code support** — Import and preview `BL2(...)` codes, then export individual items or an entire inventory.
- **Missions, world & save tools** — Edit missions, Fast Travel stations, Challenges, vehicle skins, General and Raw save data, or import skills, missions, world data and stats from another save.
- **Xbox cloud saves** — With the Xbox app signed in, browse active cloud slots and cloud backups, pull saves into your local library, and upload them back. Choose **Replace** an existing slot (backed up locally first) or **Create a new slot** (the next free slot, nothing replaced). Profile edits can be pushed to the cloud too.
- **Built-in safety rails** — A game-running guard refuses to write while Borderlands 2 is open, timestamped cloud backups are never overwritten, and local edits use atomic writes with rotating backups.

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/workbench.png" alt="Vault Workbench showing a level 80 Salvador, equipped gear and the editor tabs" width="100%">
      <br>
      <sub><b>01 · Vault Workbench</b> — Character stats, equipped gear and the full nine-tab editor on one screen.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/profile.png" alt="Account Profile dialog with golden keys, Badass Rank, tokens and stats" width="100%">
      <br>
      <sub><b>02 · Account Profile</b> — Golden keys, Badass Rank, tokens and every Badass stat.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/cloud-upload.png" alt="Upload to Cloud dialog with options to create a new slot or replace an existing slot" width="100%">
      <br>
      <sub><b>03 · Upload to Cloud</b> — Pick the exact destination: the next free slot, or replace an existing save (backed up first).</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/ready.png" alt="Empty Vault Workbench ready screen with cloud save slots in the sidebar" width="100%">
      <br>
      <sub><b>04 · Ready When You Are</b> — Start with a clean local library, then import a save or pull from a cloud slot.</sub>
    </td>
  </tr>
</table>

## Install

**[Download Borderlands-2-Save-Editor-v1.0.2-beta-win64.exe](https://github.com/MasEdits/borderlands-2-save-editor/releases/download/v1.0.2-beta/Borderlands-2-Save-Editor-v1.0.2-beta-win64.exe)** · ~24 MB · Windows 10/11 x64 · [All releases](https://github.com/MasEdits/borderlands-2-save-editor/releases)

1. **Save the exe** to a writable folder, for example `Documents\BL2 Save Editor` — rename it to `BL2 Save Editor.exe` if you like.
2. **Save [`version.json`](https://github.com/MasEdits/borderlands-2-save-editor/releases/download/v1.0.2-beta/version.json) in the same folder.** It records the installed version (`1.0.2-beta`) so the upcoming auto-updater can detect it. `SHA256SUMS.txt` on the release page lists the SHA-256 checksums.
3. **Close Borderlands 2** before editing.
4. **Double-click the exe.** On first launch the editor opens its native desktop window, creates `BL2SaveEditor_data` beside the exe, and adds Desktop and Start Menu shortcuts automatically.

Your local save library starts empty — import a local `.sav` file or pull a save from your Xbox cloud slots. Release notes and builds live on the [Releases page](https://github.com/MasEdits/borderlands-2-save-editor/releases).

## Automatic updates

**`v1.0.2-beta` is the current release; `v1.0.0-beta` remains the update baseline.**

- The release includes **`version.json`** — keep it beside the exe, so future builds can detect the installed version (`1.0.2-beta`) directly.
- Every release publishes **`latest.json`** and **`SHA256SUMS.txt`** with download URLs, file sizes and SHA-256 hashes; `latest.json` currently points at `v1.0.2-beta`.
- The in-app auto-updater will ship in a later release. When a newer version is published, it will compare its local `version.json` with the release feed, verify the downloaded exe by SHA-256, replace `BL2 Save Editor.exe` and `version.json`, and leave `BL2SaveEditor_data` (saves and backups) untouched.

This beta does not update itself yet — grab newer releases manually until the updater ships. Feed schema, version ordering and the updater flow are documented in [`UPDATES.md`](UPDATES.md).

## Requirements

- **Windows 10 or 11 (64-bit)**
- **Microsoft Edge WebView2 Runtime** — preinstalled on Windows 11 and most current Windows 10 PCs. If it is missing, the editor tells you; install the free [WebView2 Evergreen Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) from Microsoft.
- **Xbox app signed in** — only needed for Xbox cloud saves. Local `.sav` files work without it.
- **Borderlands 2 closed** while editing — the editor refuses to write while the game is running.

## Where your data lives

Everything stays on your PC in `BL2SaveEditor_data` next to the executable. If that folder is read-only, the editor falls back to `%LOCALAPPDATA%\BL2SaveEditor`.

```text
BL2SaveEditor_data\
├─ saves\                  Local saves + cloud profile mirror
├─ cloud_backups\          Timestamped snapshots taken before every cloud replace
├─ cloud_slot_names.json   Cached character names for cloud slots
└─ editor.log              Rotating diagnostic log
```

## Safety & privacy

- **Local-only by design.** The editor serves its interface at `127.0.0.1` and sends no telemetry. Cloud reads and uploads go directly from your PC to Xbox Live using the account signed into your Xbox app.
- **Backups first.** Replacing an existing cloud save always creates a local backup first, and backups are never overwritten. Creating a new slot leaves existing cloud saves untouched.
- **Game-running guard.** The editor refuses to write while Borderlands 2 is open.
- **Clean downloads.** Release downloads contain no personal saves, profiles, account IDs or machine-specific paths.

> [!WARNING]
> This beta executable is **unsigned**, so Windows SmartScreen may ask for confirmation on first launch. Choose **More info → Run anyway** only if you downloaded it from the official Releases page. Save editing can corrupt progress if used carelessly — keep your own backup of important saves and use at your own risk.

## FAQ

<details>
<summary><b>Is it really just one executable?</b></summary>

The download is `Borderlands-2-Save-Editor-v1.0.2-beta-win64.exe` plus a small `version.json` to keep beside it. Everything the editor needs is packed inside the exe. On first launch it creates `BL2SaveEditor_data` beside it for saves, backups and logs. If the Edge WebView2 Runtime is missing, the editor tells you and it can be installed free from Microsoft.

</details>

<details>
<summary><b>How do updates work?</b></summary>

`v1.0.2-beta` is the current release and `v1.0.0-beta` is the update baseline: keep `version.json` beside the exe, and every release ships `latest.json` with the new version, download URL and SHA-256. The in-app auto-updater will ship in a later release; it will detect the installed version, verify the downloaded exe against `latest.json`, replace the exe and `version.json`, and keep `BL2SaveEditor_data` untouched. Until then, download newer releases manually.

</details>

<details>
<summary><b>Do I need Python or the Xbox app?</b></summary>

No Python, no installer, no setup wizard. The Xbox app is only needed for cloud saves: when it is installed and signed in, the editor finds your account automatically. Local `.sav` files work without it.

</details>

<details>
<summary><b>Which saves can I edit?</b></summary>

Local Borderlands 2 `.sav` files, plus Xbox Series X/S cloud saves pulled through your signed-in Xbox app. The workbench covers characters, skills, inventory and bank, missions, Fast Travel, challenges, vehicles, raw save data and the account profile.

</details>

<details>
<summary><b>What happens when I upload over an existing cloud save?</b></summary>

The existing cloud save is backed up locally first, then replaced. Backups live in `BL2SaveEditor_data\cloud_backups` and are never overwritten. Choosing **Create a new slot** writes the next free slot instead (for example `Save0005`) and leaves existing cloud saves untouched.

</details>

<details>
<summary><b>Is my data private?</b></summary>

Yes. The editor serves its interface locally on `127.0.0.1` and has no telemetry. Cloud reads and uploads go directly from your PC to Xbox Live using the account signed into your Xbox app. Release packages contain no personal saves, profile, account IDs or machine-specific paths.

</details>

<details>
<summary><b>Why does Windows show a SmartScreen warning?</b></summary>

The executable is not code-signed yet, so Windows may ask for confirmation the first time you run it. Choose **More info → Run anyway** only if you downloaded it from this project's official Releases page.

</details>

## Credits & license

Personal and educational use — see [LICENSE](LICENSE) for the full notice.

- Borderlands 2 is a trademark of Gearbox Software and 2K Games. This project is not affiliated with or endorsed by Gearbox Software or 2K Games.
- Bundles the open-source [apocalyptech/borderlands2](https://github.com/apocalyptech/borderlands2) library and Gibbed Borderlands 2 data. Third-party components and game-derived material remain the property of their respective owners.

<div align="center">
<br>
<a href="https://github.com/MasEdits"><b>Built by MasEdits</b></a>
</div>
