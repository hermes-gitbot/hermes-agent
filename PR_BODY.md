feat: add Intel macOS x86_64 desktop build support

This PR adds Intel macOS x86_64 (macOS 13 Ventura+) as a first-class build target across the entire Hermes Agent release pipeline.

## What changed

**Python modules** (7 files):
- `scripts/releases/desktop_targets.py` - Added `(darwin, x64)` to `TARGETS`
- `scripts/releases/job_groups.py` - Added `darwin-x64` to `GROUP_JOBS`/`GROUP_SMOKES`
- `scripts/releases/lanes.py` - Added `macos-x64` lane + candidate/smoke/transitions jobs; `DESKTOP`/`BUNDLES`/`CHANNEL_DESKTOP`/`COMMIT_ALLOWED` all include it
- `scripts/releases/stable.py` - Added `darwin-x64` to `RECEIPT_TARGETS`/`RECEIPT_HANDOFFS`
- `scripts/releases/channel_publish.py` - Added `build-darwin-x64`/`smoke-darwin-x64` to `REQUIRED_JOBS`
- `scripts/releases/downloads_page.py` - `mac x64 dmg` valid asset + "Intel (x86_64)" arch label
- `scripts/render-builds-table.py` - macOS Intel DMG/ZIP rows + `COMMIT_JOBS` entry

**GitHub Actions workflows** (2 files):
- `.github/workflows/desktop-bundled-release.yml` - `build-darwin-x64(-commit/-release)`, `stage-receipt-darwin-x64`, `smoke-darwin-x64`, updated `publish-channel`/`commit-builds-summary`/`stable-phase-result` needs
- `.github/workflows/stable-release.yml` - `candidates-darwin-x64`, `smoke-darwin-x64`, `transitions-darwin-x64`, `macos-packaged-x64`, updated gate command list

**Branch**: `feature/intel-mac-support`

## Design rationale

Electron 44.10.2 still publishes darwin-x64 binaries (the BUILDING.md comment about Intel being dropped was Hermes-specific, not an Electron limitation). The build system is arch-agnostic (`--mac --x64` flows directly to electron-builder). Intel builds flow through the same signed+notarized macOS release-signing path as arm64.

All 30 jobs in `desktop-bundled-release.yml` and 40 in `stable-release.yml` validate correctly. Python modules compile cleanly. Tests pass: `run-electron-builder.test.mjs` (5/5), `prepare-packaging-tools.test.mjs` + `audit-bundle-arch.test.mjs` (41/41).