# Update feed & auto-update notes

**Status:** `v1.0.2-beta` is the current release in the feed (adds built-in 3D previews plus viewer stability and preview-cache fixes on top of the `v1.0.1-beta` rarity/Eridium fixes). `v1.0.0-beta` is the update baseline. No beta ships an in-app updater yet — a later release adds the updater, which will detect the installed marker and update it in place.

## Version scheme

- Versions use `MAJOR.MINOR.PATCH` with an optional prerelease suffix: `1.0.0-beta` < `1.0.0` < `1.0.1-beta` < `1.0.1` < `1.0.2-beta`.
- Git tags are `v` + version (`v1.0.2-beta`, `v1.0.1-beta`, `v1.0.0-beta`). Beta builds are published as GitHub **pre-releases**.
- `channel` (`beta` / `stable`) and `prerelease` in the manifests mirror the release. While the installed build is a beta (e.g. `1.0.0-beta`, `1.0.1-beta` or `1.0.2-beta`), the updater should accept both beta and stable builds newer than itself.

## Files

Releases publish four flat assets — no zip archive: the versioned exe, `version.json`, `latest.json` and `SHA256SUMS.txt`.

| File | Where | Purpose |
| --- | --- | --- |
| `version.json` | Repo root and release asset | Installed-version marker. Keep it beside `BL2 Save Editor.exe`; the updater reads `version` from the copy beside the exe. |
| `latest.json` | Repo root and release asset | Machine-readable update feed for the newest release. |
| `SHA256SUMS.txt` | Release asset | SHA-256 checksums for the exe, `latest.json` and `version.json`. |

### Installed marker — `version.json`

```json
{
  "schema": 1,
  "name": "Borderlands 2 Save Editor",
  "version": "1.0.2-beta",
  "tag": "v1.0.2-beta",
  "channel": "beta",
  "prerelease": true,
  "published_at": "2027-01-01T22:53:32Z",
  "repository": "https://github.com/MasEdits/borderlands-2-save-editor",
  "executable": "BL2 Save Editor.exe"
}
```

The release asset is identical to this file. Keep it beside the exe; after an update, replace `version.json` beside the exe with the new release's copy (available at `assets.marker.url`).

### Update feed — `latest.json`

```json
{
  "schema": 1,
  "name": "Borderlands 2 Save Editor",
  "version": "1.0.2-beta",
  "tag": "v1.0.2-beta",
  "channel": "beta",
  "prerelease": true,
  "published_at": "2027-01-01T22:53:32Z",
  "repository": "https://github.com/MasEdits/borderlands-2-save-editor",
  "release_url": "https://github.com/MasEdits/borderlands-2-save-editor/releases/tag/v1.0.2-beta",
  "executable": "BL2 Save Editor.exe",
  "data_dir": "BL2SaveEditor_data",
  "package": [
    "BL2 Save Editor.exe",
    "version.json"
  ],
  "assets": {
    "exe": {
      "name": "Borderlands-2-Save-Editor-v1.0.2-beta-win64.exe",
      "size": 25096159,
      "sha256": "4e1bf47577772df74f9e3b9e0b3c637a96279b6229f388ef9d7a6a5cc58e67ad",
      "url": "https://github.com/MasEdits/borderlands-2-save-editor/releases/download/v1.0.2-beta/Borderlands-2-Save-Editor-v1.0.2-beta-win64.exe"
    },
    "marker": {
      "name": "version.json",
      "url": "https://github.com/MasEdits/borderlands-2-save-editor/releases/download/v1.0.2-beta/version.json"
    },
    "manifest": {
      "name": "latest.json",
      "url": "https://github.com/MasEdits/borderlands-2-save-editor/releases/download/v1.0.2-beta/latest.json"
    },
    "checksums": {
      "name": "SHA256SUMS.txt",
      "url": "https://github.com/MasEdits/borderlands-2-save-editor/releases/download/v1.0.2-beta/SHA256SUMS.txt"
    }
  }
}
```

`latest.json` is the canonically formatted copy committed at the repo root. There is no `assets.zip` entry: releases ship the exe directly, not as an archive.

Feed URLs:

- `https://raw.githubusercontent.com/MasEdits/borderlands-2-save-editor/main/latest.json` — always the newest published release (keep `main`'s copy updated at release time; currently `v1.0.2-beta`).
- `https://github.com/MasEdits/borderlands-2-save-editor/releases/download/v1.0.2-beta/latest.json` — immutable per-release copy for the current release.
- `https://github.com/MasEdits/borderlands-2-save-editor/releases/download/v1.0.1-beta/latest.json` — archived feed for `v1.0.1-beta`.
- `https://github.com/MasEdits/borderlands-2-save-editor/releases/download/v1.0.0-beta/latest.json` — archived baseline feed for `v1.0.0-beta`.

GitHub's `releases/latest` page and the API `/releases/latest` endpoint **ignore pre-releases**, so do not use them while the newest build is a beta. Use `latest.json` or the releases list API and filter by channel/tag instead.

## How the next version detects and updates

1. **Installed version** — read `version.json` next to the running exe (`Path(sys.executable).with_name("version.json")` when frozen; normally `BL2 Save Editor.exe`). If the file is missing, treat the install as `0.0.0` and fall back to the release tag that was installed. The current exe has no Windows `FileVersion` resource, so `version.json` is authoritative; embed `FileVersion`/`ProductVersion` in later builds as a secondary signal if useful.
2. **Check** — fetch `latest.json` over HTTPS with a short timeout (for example 5 s), on a background thread at startup and from a manual **Check for updates** action. Never block editor startup on the network.
3. **Compare** — parse SemVer: split `-beta`, compare the numeric triple first, a stable version beats the same number with `-beta`, and a missing pre-release is lower than any pre-release. Offer an update when `remote.version` is newer than the local version (and allow re-installing the same version if desired).
4. **Download** — download `assets.exe.url` to a temp file under `%TEMP%`, then verify byte size and SHA-256 against `assets.exe.size` / `assets.exe.sha256`. Abort on mismatch and delete the temp file. `assets.marker.url` fetches the new `version.json`; `assets.checksums.url` is for manual verification.
5. **Apply** — close the editor window, replace the installed exe (`Path(sys.executable)`, normally `BL2 Save Editor.exe`; rename the running exe to `BL2 Save Editor.exe.old`, move the verified exe into place, then relaunch), and replace `version.json` beside it with the new release's copy. Never touch `BL2SaveEditor_data\` (saves, cloud backups, slot names, log) — it belongs to the user. Log failures to `editor.log`.
6. **Rollback** — if relaunch fails, restore `BL2 Save Editor.exe.old` and the previous `version.json`.

Because the app is a PyInstaller one-file exe, the running process cannot overwrite itself in place; use a small helper/relauncher script or `cmd /c` after the editor exits (wait for the process, swap the file, start the new exe, delete `.old` on success).

## Public repo access

`MasEdits/borderlands-2-save-editor` is **public**, so the updater needs no token to reach the feed or assets:

- Feed: `https://raw.githubusercontent.com/MasEdits/borderlands-2-save-editor/main/latest.json` (or the release asset URL).
- Assets: `assets.exe.url`, `assets.marker.url`, `assets.manifest.url` and `assets.checksums.url` all resolve anonymously (verified with a plain HTTPS request).

If the repository is ever made private again, anonymous update checks will fail (GitHub returns 404/401 without auth) — make it public again or host `latest.json` and the exe at a public HTTPS URL. Do not embed a GitHub token in the client.

## Release checklist (each new version)

1. Bump `version.json` (`version`, `tag`, `published_at`, `channel`, `prerelease`).
2. Copy the exe to `Borderlands-2-Save-Editor-v<version>-win64.exe` — publish the exe directly; no zip.
3. Generate `SHA256SUMS.txt` covering the exe, `latest.json` and `version.json`.
4. Write `latest.json` with the new tag, hashes, sizes and URLs; update README badges/download links and `CHANGELOG.md`.
5. Commit, tag `v<version>`, push `main` and the tag.
6. Create the GitHub release (`--prerelease` for beta) and upload the exe, `version.json`, `latest.json` and `SHA256SUMS.txt`.
7. Test from an installed previous version: the app detects the newer version, SHA-256 matches, the exe and `version.json` are replaced, and saves survive.
