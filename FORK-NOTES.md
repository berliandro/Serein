# Fork notes — controlled Serein build

Audited upstream commit: `6d1fa13f776545492a0250ca3973c54890d8a286`
Fork branch: `stable`
Local build path: `D:\Serein-build` (junction to `D:\! Coding\repo-auditor\work\Serein-fork`)
Target dir: `D:\Serein-target`

## Fork commits

- `1b870c90` chore(fork): disable self-updater and pin catalog to fork
- `1ab898c3` chore(fork): remove agent instruction files
- audited tag: `audited-6d1fa13`

## Code changes

- `apps/desktop/src/updater.rs:21` — releases API points to `berliandro/Serein`.
- `apps/desktop/src/updater.rs:695` — expected asset URL points to `berliandro/Serein`.
- `apps/desktop/src/updater.rs:117,122-123` — parameter renamed `_enabled`; `let enabled = false;` forces the early return in `sync`, so no check, download, restart or install can run.
- `apps/desktop/src/extensions.rs:25` — catalog pinned to `berliandro/Serein/stable/extensions/catalog.json` (user-triggered extension browser only).
- `AGENTS.md` and `.agents/` removed; no build references existed.

## Toolchain installed for the build

| Tool | Version | Path |
|---|---|---|
| Rust | 1.99.1 (pinned) | rustup |
| Visual Studio | 2022 Community, MSVC 19.44 | `C:\Program Files\Microsoft Visual Studio\2022\Community` |
| CMake | 4.4.4 | `C:\Program Files\CMake\bin` |
| LLVM/libclang | 23.1.6 | `C:\Program Files\LLVM\bin` |
| Go | 1.27.4 | `C:\Program Files\Go\bin` |
| NASM | 3.02 | `C:\Users\nberl\AppData\Local\bin\NASM` |
| GitHub CLI | 2.106.0 | `C:\Program Files\GitHub CLI\gh.exe` |

WebView2 runtime was already present.

## Build

```
cargo build --release --locked -p serein
Finished release profile [optimized + debuginfo] in 77m 23s
```

Windows path caveat: the workspace path contains `!`, which NASM/MSBuild's `cmd` layer expanded and broke the BoringSSL include path. The build therefore runs through the junction `D:\Serein-build` with `CARGO_TARGET_DIR=D:\Serein-target`.

Built release binary: `D:\Serein-target\release\serein.exe` (default features)
Size: 109,879,808 bytes
SHA-256: `1b836ae8f42ff83f36ca7dcc290f9f6a6854f298eedba36fd6f92cf3092332a6`

## Static verification

- `api.github.com/repos/ViceVerse-cz`: **0 occurrences** in the binary.
- `api.github.com/repos/berliandro/Serein/releases`: 0 occurrences (disabled path was dead-code eliminated).
- `github.com/berliandro/Serein/releases/download`: 0 occurrences (same).
- `berliandro/Serein/stable/extensions/catalog.json`: present (extension browser only).
- One `ViceVerse-cz` UI link remains in the About/project link (not a download or update path).

## Package and portable install

- `cargo xtask package` built `dist/serein.exe` with `--no-default-features`.
- dist size: 109,879,808 bytes; SHA-256: `9ac92098d37dc3e4f7f7a65d2e6723728d7a358d30891b118abf9de50968ecc6`
- Installed: `C:\Users\nberl\AppData\Local\Programs\Serein\serein.exe` (same SHA-256).
- Start Menu shortcut: `C:\Users\nberl\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Serein.lnk`
- NSIS installer skipped because `makensis` is absent; per-user portable install used.

## cargo audit (post-audit verification)

`cargo-audit 0.23.0` on the exact lockfile found **1 vulnerability**:

- `RUSTSEC-2026-0387` — `crypto-bigint 0.5.5` timing variability. Reached through `elliptic-curve` → `p256/k256/p384` → `davey/openmls` (voice DAVE/MLS E2EE and HPKE), **not** the token/REST path. Patched only in `>=0.7.6`; the p256 0.13 chain cannot move yet.
- Warnings only: unmaintained `ttf-parser`, `zbus_names`, `zvariant`, `zvariant_derive`; yanked `async-executor`, `wasmi`, `wasmi_core`.

Recorded as `F-022` in `audit-kit/reports/FINDINGS.md`.

## Pending

- [x] `cargo xtask package` → `dist/` portable output.
- [x] binary/updater static verification.
- [x] `cargo audit` on the exact lockfile.
- [x] portable install under `%LOCALAPPDATA%\Programs\Serein`.
- [ ] launch + throwaway Discord account login (user action).

## GitHub fork

- Fork: https://github.com/berliandro/Serein (public, default branch `main`)
- Pushed branch: `stable` at `46e993d5ceec53a3aff31e0bacae592f8bf568e7`
- Pushed tag: `audited-6d1fa13` → `6d1fa13f776545492a0250ca3973c54890d8a286`
- GitHub Actions: **disabled** on the fork (`{"enabled":false}`).
- Local audit clone remains `repo/`; `upstream` remote points at ViceVerse-cz/Serein for future controlled diffs.
