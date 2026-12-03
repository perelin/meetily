# Meetily P2 — Fork Rules (`perelin/meetily`)

This repository is a personal macOS fork of `Zackriya-Solutions/meetily` built and installed as **Meetily P2** (`/Applications/Meetily P2.app`).

## Mandatory Workflow Before Any Work

1. **Always check upstream first:**
   Before making changes or building a new version, fetch upstream and check whether there are new commits or releases worth pulling/rebasing into our fork branch:
   ```bash
   git fetch upstream --tags
   git log HEAD..upstream/main --oneline
   ```
   Summarize relevant upstream changes to the user and ask whether to rebase/merge them before starting new feature work.

2. **Keep custom commits clean & rebasable:**
   - Keep fork-specific build patches separate from feature commits so rebasing onto new upstream releases stays painless.
   - Avoid modifying upstream lockfiles unnecessarily (e.g. revert `frontend/pnpm-lock.yaml` if pnpm 12 only rewrote it due to `pnpm.overrides`).

## App Naming & Parallel Installation

- **`productName`:** `"Meetily P2"` (produces `Meetily P2.app` and sets the macOS app/window title).
- **`identifier`:** Keep `"com.meetily.ai"` unchanged so **Meetily P2** shares the exact same data/config directory (`~/Library/Application Support/com.meetily.ai/`) with the official `/Applications/meetily.app`.
- **Important:** Never run `Meetily P2.app` and `meetily.app` simultaneously (SQLite DB and CoreAudio capture would collide).

## Local macOS Build & Install

This fork includes two local Cargo patches in `patches/` (wired in workspace `Cargo.toml`) so builds work on macOS with only Xcode Command Line Tools and Rust 1.100+:
- `patches/cidre`: falls back to CommandLineTools `/usr/bin/clang` + `/usr/bin/ar` when `xcodebuild` is unavailable.
- `patches/tauri-build`: handles Cargo 1.100+'s deeper `OUT_DIR` layout (`target/<profile>/build/<pkg>/<hash>/out`).
- `createUpdaterArtifacts` is set to `false` in `frontend/src-tauri/tauri.conf.json`.

### Build only `.app` (fast, avoids `.dmg` disk overhead)

1. If `frontend/src-tauri/binaries/llama-helper-aarch64-apple-darwin` does not exist yet:
   ```bash
   (cd llama-helper && CMAKE_DISABLE_FIND_PACKAGE_OpenSSL=TRUE cargo build --release --features metal)
   mkdir -p frontend/src-tauri/binaries
   cp target/release/llama-helper frontend/src-tauri/binaries/llama-helper-aarch64-apple-darwin
   ```
2. Build `Meetily P2.app` (with pnpm 12, run `--no-frozen-lockfile` and restore `pnpm-lock.yaml` afterward):
   ```bash
   cd frontend && pnpm install --no-frozen-lockfile && pnpm tauri build --bundles app -- --features coreml && git checkout -- pnpm-lock.yaml
   ```
3. Install to `/Applications/` (make sure Meetily P2 is closed first):
   ```bash
   rm -rf "/Applications/Meetily P2.app"
   cp -R target/release/bundle/macos/"Meetily P2.app" "/Applications/Meetily P2.app"
   ```

## Current Fork Features

- **Floating recording indicator** (ported from `Zackriya-Solutions/meetily#523` onto `v0.5.0` with `StopOutcome` handling).
