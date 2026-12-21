# Rebranding Record — Kothabunon Core Library

## Fork History

This repository is a fork of **Kothalipi/kothalipi** (the core Rust library component of the Kothalipi voice-typing ecosystem), rebranded as **Kothabunon Core** under the **Bunon-Fabrics** organization.

| | Original (Kothalipi) | Rebranded (Kothabunon) |
|---|---|---|
| Organization | `Kothalipi` | `Bunon-Fabrics` |
| Repository URL | `https://github.com/Kothalipi/kothalipi` | `https://github.com/Bunon-Fabrics/kothabunon-core` |
| Crate names | `kothalipi-core`, `kothalipi-cli` | `kothabunon-core`, `kothabunon-cli` |
| Binary name | `kothalipi` | `kothabunon` |
| Android namespace | `com.kothalipi.android` | `com.kothabunon.android` |
| Android app id | `com.kothalipi.android` | `com.kothabunon.android` |
| Gradle project | `kothalipi-android` | `kothabunon-android` |
| Env vars | `KOTHALIPI_MODEL`, `KOTHALIPI_WHISPER_BIN` | `KOTHABUNON_MODEL`, `KOTHABUNON_WHISPER_BIN` |
| Display name | Kothalipi | Kothabunon |
| Bengali name | কোথালিপি | কথাবুনন |

## Changes Made

### Source Code
- Renamed crates: `kothalipi-core` → `kothabunon-core`, `kothalipi-cli` → `kothabunon-cli`
- Renamed crate directories under `crates/`
- Replaced all `Kothalipi` → `Kothabunon` and `কোথালিপি` → `কথাবুনন` in `.rs` source files
- Replaced package metadata (`name`, `description`, `authors`, `repository`, `homepage`) in all `Cargo.toml` files
- Updated `Cargo.lock` package names
- Renamed temp file patterns in tests (`kothalipi-test` → `kothabunon-test`, `kothalipi-{}-{n}` → `kothabunon-{}-{n}`)
- Updated environment variable names

### Build Configuration
- Android `namespace` and `applicationId`: `com.kothalipi.android` → `com.kothabunon.android`
- Gradle `rootProject.name`: `kothalipi-android` → `kothabunon-android`
- Signing key path: `~/.kothalipi-keys/` → `~/.kothabunon-keys/`

### Documentation & Branding
- `README.md`: all Kothalipi references replaced, new repository URLs, new install URLs
- `LICENSE`: copyright holder changed to Kothabunon contributors
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`: project name updated
- All `docs/` files: references updated
- All `apps/` README files: names updated
- `assets/brand/`: all SVG/PNG/ICNS filenames renamed (`kothalipi-*` → `kothabunon-*`)
- `.github/ISSUE_TEMPLATE/*`: project name and URLs updated

### New Files
- `REBRANDING.md` (this file) — fork history and change summary
- `.gitignore` — excludes `.claude/`, `.claude/skills/`, internal notes, archives

## License

MIT License. Original Kothalipi code remains under MIT (see original LICENSE).
Credits: the core began as a fork of [Handy](https://github.com/cjpais/Handy) by CJ Pais (MIT).

## Verification

- `cargo check` — passed
- `cargo clippy` — passed
- `cargo fmt` — applied
- `cargo test` — passed
