# SnakeOS OTA (`bitra` — One UI 9 / Android 17)

Official OTA manifest & per-version changelog feed for **SnakeOS (`bitra` / realme GT Neo 2)**.

## Raw Manifest URL
```text
https://raw.githubusercontent.com/Subodhkr360/snakeos-bitra-ota/main/manifest.json
```

This URL is configured in `/system/build.prop`:
```ini
ro.snakeos.ota_url=https://raw.githubusercontent.com/Subodhkr360/snakeos-bitra-ota/main/manifest.json
```

## How It Works
- **`Last update` / `Current software` page** reads the entry in `response[]` whose `device` is `"bitra"` and `version` matches the currently installed `ro.unica.version` (or `ro.snakeos.version`), caches it offline, and renders the full changelog.
- **`Check for updates`** compares `timestamp` against the installed build (`ro.snakeos.timestamp` / `ro.unica.timestamp` / `ro.build.date.utc`). An update is offered only when a newer entry has a valid HTTPS `url` pointing directly to a recovery-flashable `.zip`.
- Older versions stay in `response[]` so installed devices can always view their own version changelog.

## Hosting Large ROM Packages
| Method | Max Single File Size | Works with `SnakeOS Updates`? |
| --- | --- | --- |
| Git repo commit | **100 MB** (`50 MB` warning) | **No** — only store `manifest.json` & text files in git |
| GitHub Releases (same repo) | **2.0 GB** per asset | **Yes** (direct HTTPS + HTTP `Range` resume) — ideal for incremental/patch zips or split zips |
| External direct host (Cloudflare R2, SourceForge, Archive.org) | **> 2 GB** (5–10+ GB full ROM zips) | **Yes** — put the direct HTTPS download URL in `"url"` inside `manifest.json` |

## Publishing a New Update
1. Build a recovery-flashable `.zip` and compute its size (bytes) and SHA-256 checksum.
2. Upload the `.zip` to GitHub Releases (`≤ 2 GB`) or Cloudflare R2 / SourceForge (`> 2 GB`).
3. Append a new object to `"response"` in `manifest.json` with a newer `timestamp`, `version`, `size`, lowercase `sha256`, direct HTTPS `url`, and `changelog` array, then commit & push to `main`.
