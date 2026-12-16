# Build and verification

## Toolchain

- Windows x64
- Go 1.26.1 (pinned by `go.mod`)
- GNU `windres` available on `PATH`
- Windows PowerShell 5.1 or newer PowerShell

Go dependencies are pinned in `go.mod`/`go.sum` and documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Build caches and temporary files are redirected to `.cache/go-build` and `.tmp/go` inside the project.

## Commands

Run the complete source checks:

```powershell
./scripts/test.ps1
```

The test script runs all normal vet analyzers except `unsafeptr`. Win32 callbacks must reconstruct SDK-owned structures from `LPARAM`; those conversions are isolated to the shell callback boundary and are covered by the Windows integration tests.

Build console Debug plus Windows GUI Release, injection helper and update helper:

```powershell
./scripts/build.ps1
```

Verify the real emitted PE subsystem, icon, VERSIONINFO and portable layout:

```powershell
./scripts/verify-artifact.ps1
```

Generate and reopen a deterministic S12-compatible portable ZIP with a SHA-256 sidecar:

```powershell
./scripts/package-portable.ps1
```

Packaging builds and reopens a hidden candidate before publishing it. A
same-version ZIP is immutable: deterministic reruns may repair its checksum,
but different content is rejected instead of overwriting the existing
candidate. For a new version, the checksum is published before the ZIP so an
interrupted publish cannot expose an unverified ZIP without its sidecar.

The current version's portable archive output path is
`artifacts/release/GenshinTools-1.7.1-windows-amd64-portable.zip`.
Its adjacent `.zip.sha256` file records the archive digest; the embedded
`release.json` records individual product file sizes and digests, and
`build-info.json` identifies the clean source commit used for the build.
Version 1.5.7 adds bounded retries for transient module snapshot failures
after DLL loading, without retrying unrelated errors or resetting the
injection timeout budget.
Version 1.6.0 adopts the official FuFuPlugin 1.7.0 package path through the
GitHub Contents API and re-inspects the selected game immediately before
plugin repair, compatibility audit and injection launch. A game update that
finishes while the launcher remains open therefore refreshes the candidate
instead of reaching the elevated helper with stale version metadata.
Versioned archives belong under `artifacts/release/`; the repository root does
not retain historical ZIPs or checksum sidecars.

Version 1.7.1 displays and accepts key names for every plugin `key` field while
preserving numeric INI compatibility. Round-trip coverage includes number-row
and keypad keys, side-specific modifiers, browser/media keys, invalid input,
disk-write failures and reopening the native editor.

Version 1.7.0 follows FufuLauncher 1.7.2.2 / game 7.2, adds declared plugin
game-version checks and offline Authenticode checks at install and helper audit,
reports verified resource reuse, and extends transactional legacy channel-SDK
cleanup. See `docs/upstream-adoption-2026-11-05.md` for pinned package hashes,
scope dispositions, commands, and the distinction from the repository baseline.

From `1.3.2`, the portable package contains the project-owner supplied legacy
compiled `AHK_F.exe` and its distribution notice. Binary inspection identifies
an embedded AutoHotkey v1.0.48.05 runtime, so the package also carries
`LICENSES/AutoHotkey-v1.0-GPL-2.0.txt` and the exact official corresponding source
at `SOURCES/AutoHotkey-v1.0.48.05-source.zip`. It does not use a separate `.ahk`
file or the former replacement v1.1.37.02 runtime. Build, runtime launch, artifact
verification and update staging reject missing or hash-mismatched required
materials.

Run the complete short S13 automated release matrix:

```powershell
./scripts/test-s13-release.ps1
```

When the desktop is in use, run `./scripts/test-s13-release.ps1 -BackgroundOnly`.
This excludes visible capture/overlay windows, real input loopback, GUI lifecycle
and GUI-driven launch checks. The JSON report records those skips and uses
`automated-background-passed`, rather than claiming a complete desktop matrix.
For source checks alone, use `./scripts/test.ps1 -Race -BackgroundOnly`.

Deploy a verified portable package to an existing portable installation:

```powershell
./scripts/deploy-portable.ps1 -Target 'D:\tools\01_Game_tools\Genshin_Tools'
```

The deploy command validates the ZIP and every manifest hash before changing the
target. It preserves only `data/`, transactionally replaces all product files,
and removes files retired by newer releases. A target-specific system mutex
rejects concurrent deployers, while a write-through transaction journal recovers
an interrupted backup/install/rollback on the next run. Do not deploy by
repeatedly extracting with `-Force`, because that leaves obsolete executables,
licenses and corresponding-source archives in the installation.

Run the S02 GUI lifecycle, second-instance, tray, recovery and stress checks:

```powershell
./scripts/test-s02-shell.ps1
```

Run the S03 input state-machine, hook lifecycle and swallowed real `SendInput` capture gates:

```powershell
./scripts/test-s03-input.ps1
```

Run the S05 real-process pure-launch smoke test after building the release executable:

```powershell
./scripts/test-s05-launch.ps1
```

Run the bounded S09 PE/module/helper and owned-process injection fixture gates:

```powershell
./scripts/test-s09-injection.ps1
```

Optionally run a one-minute captured soak for each of keyboard/left/right (about three minutes total):

```powershell
./scripts/test-s03-input.ps1 -SoakMinutes 1
```

Clean transient build outputs and caches:

```powershell
./scripts/clean.ps1
```

This removes `build/`, `dist/`, `.cache/`, `.tmp/` and generated resource
objects. It intentionally retains verified release ZIPs under `artifacts/`;
historical release candidates must be removed explicitly after confirming the
current ZIP and sidecar.

## Versioning

- `config/VERSION` is the single source for the product SemVer.
- `scripts/build.ps1` stamps the same version into Go build information and Windows VERSIONINFO.
- The numeric Windows file version adds a fourth zero component; `0.1.0` becomes `0.1.0.0`.
- The Git commit, UTC build time, Go version and target are recorded in `dist/build-info.json`.
- `BUILD_COMMIT` is only for a source archive that has no `.git` directory. A release built from a Git worktree must be clean and must use the identity detected by `scripts/build.ps1`; do not override a dirty worktree with `HEAD`.
- Set `SOURCE_DATE_EPOCH`, or pass `-BuildTimeUtc`, to make the recorded build time deterministic.

Example deterministic invocation:

```powershell
$env:SOURCE_DATE_EPOCH = '1784260800'
$env:BUILD_COMMIT = '0123456789ab'
./scripts/build.ps1 -Configuration Both
```

## Generated files

- `tools/icon` deterministically generates `assets/app.ico` from the checked-in `assets/app-icon-source.png`.
- `build/app.generated.rc` and `cmd/genshin-tools/app.syso` are generated by the official build script.
- `dist/GenshinTools-debug.exe` uses the console subsystem for diagnostics and embeds the main `requireAdministrator` manifest.
- `dist/GenshinTools.exe` uses the Windows GUI subsystem and embeds `requireAdministrator`, required for same-integrity AHK restart and control.
- `dist/GenshinTools-injector.exe` is the Windows-GUI-subsystem x64 injection helper with an `asInvoker` helper manifest; the main UI does not load injection modules.
- The retired `GenshinTools-input.exe` worker is no longer built or included in portable/update packages. On first startup, current versions also remove that product-owned legacy file from an upgraded installation root. Keyboard repeat is provided only by bundled `AHK_F.exe`.
- `dist/GenshinTools-updater.exe` is the Windows-GUI-subsystem x64 update helper with the same `asInvoker` helper manifest.
- Runtime state belongs under `data/` next to the executable, including `logs/`, `cache/`, `staging/` and `injection/modules/`.
