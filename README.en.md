# EOStage Extension Hub (`eostage-hub`)

[简体中文](README.md) | English

The official extension registry and on-demand distribution repository for [EOStage](https://github.com/hhanmj/EOStage), hosting binary runtime components and curated, verification-backed executable plugins.

> **Architecture Note**: Core scientific workflows and GEE engineering guardrails (Sentinel-1/ALOS-2 SAR pairing, DEM vertical datum conversion, POEORB matching, the 15-reference GEE methodology & practice handbook, and 99 runnable recipes) are bundled directly inside EOStage. This hub does not duplicate built-in workflows or distribute methodology-only bundles; curated plugins accepted here must ship at least one genuinely executable tool or MCP server (never pure prompt wrappers or `tauri://` stubs).

## Repository Layout

- `registry.json` — Extension index (Schema v2) recording release URLs, platform constraints, byte sizes, and 64-char lowercase SHA-256 digests.
- `blocklist.json` — Revocation list to block broken or unsafe entries by `id` or `sha256`.
- `components/` — Runtime component notes (large binary archives are hosted in `v1.1.0` Releases rather than tracked as Git blobs).

## Current Entries (4 · Runtime Components)

### Runtime Components (4 entries · 5 Release archives)

| ID | Version | Platforms | Description |
| --- | --- | --- | --- |
| `vertical-grid-egm96` | `1.0.0` | All platforms | NGA 15' global geoid grid (EPSG:5773) |
| `vertical-grid-egm2008` | `1.0.0` | All platforms | NGA 2.5' high-resolution global geoid grid (EPSG:3855) |
| `native-gis-runtime` | `1.0.0` | `Windows x64` / `macOS Apple Silicon` | Private GDAL / PROJ dynamic runtime & projection data (per-platform packages) |
| `compat-worker` | `1.0.0` | `windows-x86_64` | Isolated compatibility worker for Windows x64 |

## Registry & Validation Format

### `registry.json` Entry Schema

```json
{
  "id": "my-eo-plugin",
  "name": "Sample EO Plugin",
  "kind": "plugin",
  "version": "1.0.0",
  "author": "Author",
  "license": "GPL-3.0-or-later",
  "category": "insar-sar",
  "description": "Short summary of executable capabilities",
  "package": "plugins/my-eo-plugin-1.0.0.zip",
  "sha256": "<64-char-lowercase-sha256>",
  "size": 12345,
  "install_root": "plugins/my-eo-plugin",
  "platforms": [
    "windows-x86_64",
    "macos-aarch64",
    "macos-x86_64",
    "linux-x86_64",
    "linux-aarch64"
  ]
}
```

- Core fields: `id`, `name`, `kind` (`component` / `plugin` / `skill`), `version`, `package` (relative path or official Release HTTPS URL), `sha256`, `size`, and `platforms` (or per-platform `platform_packages`).
- The client verifies exact byte `size` and `sha256` before extraction and rolls back cleanly on failure.

### `blocklist.json` Format

```json
{
  "version": 1,
  "updated_at": "2026-11-09T07:42:12Z",
  "blocked": [
    {
      "id": "bad-plugin",
      "sha256": "<optional: target a specific bad hash>",
      "reason": "Short user-facing reason"
    }
  ]
}
```

## Mirrors & Client Usage

- **Dual-Mirror Sync**: Hosted on GitHub and automatically mirrored to GitCode (commits, tags, and `v1.1.0` Release assets) via `.github/workflows/sync-mirror.yml`; the desktop client fetches from GitCode first and automatically falls back to GitHub Releases when needed.
- **Client Entry Points**: In EOStage, open **Extensions & Skills → Plugins** to manage or import `.zip` plugin bundles, or open **Settings → Runtime & Tools** to install geoid grids and native GIS runtime components online or from local packages.

## Contributing & Reporting Issues

- **Submitting new plugins**: Include an explicit open-source license, at least one executable tool or standalone MCP server with verification evidence, and zero local paths, credentials, or malicious code. Maintainers verify contents and SHA-256 digests before adding entries to `registry.json`.
- **Reporting broken or unsafe entries**: Open a repository Issue with the entry `id` and observed failure.
