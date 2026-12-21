# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

WiresX 2 YSF Bridge (by M5LEE, GPL-3.0-or-later) is a Windows-only tool that links the room connected in the official Yaesu WIRES-X application to a YSF reflector. It sits between WIRES-X and a genuine HRI-200 on a com0com virtual serial pair, emulating the radio toward WIRES-X and forwarding digital voice and caller metadata to and from YSF over UDP.

Stack: C# compiled with the in-box .NET Framework 4.8 `csc.exe`, Windows PowerShell 5.1 scripts, and an NSIS installer. There is no `.sln`, `.csproj`, NuGet or package manager; `build.ps1` is the whole build.

## Commands

Everything runs on Windows x64 only. Nothing here builds or runs on Linux/macOS (no `pwsh`/`mono` path is supported); off Windows, the only verification is the `Windows offline build` GitHub Actions workflow, which runs `.\build.ps1` on `windows-latest` for every push and PR.

```powershell
# Full build + all test suites (from the repo root)
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\build.ps1

# Compile only
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -SkipTests

# Installer (after a successful build; needs NSIS 3). Output goes to dist\
New-Item -ItemType Directory -Force .\dist
makensis .\installer\installer.nsi

# Check an extracted installer/source payload's licence files before publishing
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tools\Assert-DistributionNotices.ps1 -Root C:\Temp\BridgePayload
```

Output: `bin\` (application, DLLs, copied scripts, `vendor`, `artifact-hashes.json`) and `tests\bin\` (test executables). Success prints `BUILD_OK <bin>`.

There is no separate linter. The build parses every `src\*.ps1` for syntax errors and compiles all C# with `/warnaserror+`.

### Running a single test

There is no test runner or discovery. Each suite is its own compile-and-run block in `build.ps1`, and the arguments differ per suite. To run one:

1. Run a full `.\build.ps1` once so `bin\` and `tests\bin\` are populated (`-SkipTests` does not copy the DLLs into `tests\bin`).
2. Copy that suite's lines out of `build.ps1` and run them, substituting `$csc`, `$bin`, `$tests` and `$root`.

Things that differ between suites:

- PowerShell suites take `-Bin <bin>`; a few take `-AdapterPath`/`-AssemblyPath`/`-Fixture` instead.
- `ConfigTests.cs` and `ProtocolTests.cs` live in `src\`, not `tests\`. `ProtocolTests.exe` needs `--self-test`.
- Several C# suites take a fresh fixture directory argument (a GUID-named folder under `tests\`).
- UI suites (`LauncherUiTests`, `AutomaticRecoveryUiTests`, `YsfApplyUiTests`) drive real WinForms controls and need `/r:System.Windows.Forms.dll /r:System.Drawing.dll`.

A new test file does nothing until its compile and run lines are added to `build.ps1` by hand. Tests are plain console programs or scripts using a local `Check(condition, name)` helper that throws on failure; exit code is the result.

## Architecture

### Build outputs

| Output | Sources | Namespace / role |
|---|---|---|
| `BridgeConfigCore.dll` | `YsfCatalog.cs`, `BridgeConfigCore.cs`, `LiveYsfLink.cs`, `YsfApplyStore.cs` | `CumbriaCQ.Configuration`, `CumbriaCQ.Catalog`: settings store, reflector catalogue, live YSF link state machine, apply-request store |
| `BridgeProtocol.dll` | `OfflineCore.cs`, `YsfWire.cs`, `VoiceEngine.cs` | `CumbriaCQ.Offline`: serial frame parser, HRI/radio reply emulation, YSF wire encoding (FICH, V/D2), voice engine, native log reading |
| `Bridge.exe` | `BridgeConfigEditor.cs`, `LauncherForm.cs`, `AssemblyInfo.cs` | WinForms UI; references `BridgeConfigCore.dll` only |

`Bridge.exe` is one executable with modes chosen by argument (`BridgeConfigEditor.cs` `Main`): no argument opens the YSF room/config editor, `--launcher` the numbered status window (single instance, self-elevates), `--autostart` the same window started from sign-in, `--setup` elevates into `station-setup.ps1`, and `--smoke-test <dir>` is for tests.

The C# UI never loads `BridgeProtocol.dll`. All runtime work happens in PowerShell processes that load the DLLs with `[Reflection.Assembly]::LoadFrom` after checking them against `artifact-hashes.json` (`Assert-Binary`).

### Runtime process chain

`LauncherForm` → `BridgeSupervisor.ps1 -Start -UntilStopped` (detached, hidden; its lifetime must not depend on the UI) → children:

1. **Adapter** (`voice-adapter.ps1`, or `capture-startup-adapter.ps1` with `-Capture`): opens the physical HRI-200 port and the com0com adapter port, then prints an `ADAPTER_READY;...` line. The supervisor waits for that exact line in the adapter's redirected stdout.
2. **WIRES-X** itself (`Wires-X.exe`), launched only after the adapter is ready. The adapter refuses to start if WIRES-X is already running.
3. **Observer** (`observe-room-extended.ps1`): reads the WIRES-X main-window log control via Win32 messages and writes a room proof every 2 s.

The adapter is the data plane: a single-threaded 10 ms loop that parses serial frames from WIRES-X, answers radio queries from the saved radio profile, passes only `M00`/`M10`/`R6423` through to the physical HRI-200, and exchanges `YSFP`/`YSFD`/`YSFU` datagrams with the reflector. Protocol logic lives in `VoiceEngine` (`OnClient`, `OnReflector`, `Tick`, `ControlTick`, `Stop`), which returns a `BridgeBatch` of serial frames and network packets for the script to send.

Voice is forwarded in either direction only while all three gates hold: `$configured` (WIRES-X completed the radio configuration exchange), `$roomVerified` (a fresh room proof, at most 8 s old, bound to this tag and the exact WIRES-X PID and start time), and `$linkHealthy` (the reflector is acknowledging polls). Any gate closing calls `engine.Stop`.

`BridgeSupervisor.ps1` runs the same `Invoke-Lifecycle` orchestration over an `$ops` hashtable of script blocks, which is how tests substitute fake dependencies.

### File-based IPC in the station root

Processes coordinate only through files under `%LOCALAPPDATA%\M5LEE\WIRESX-to-YSF-Brtidge` (`$script:Root` in `PublicRuntime.ps1`), named by a per-session tag `bridge<32 hex>`:

| File | Writer → reader | Purpose |
|---|---|---|
| `station.json` | setup → all | Gateway callsign, three COM ports, `Wires-X.exe` path, radio-profile hash |
| `bridge-config.json` | config editor → adapter | YSF host/port/DG-ID for next start |
| `private-baseline\radio-profile.json` | capture → adapter | Captured radio metadata, ACL-protected, hash-bound to `station.json` |
| `launcher-state\owner.json` + `owner.lock` | supervisor | Ownership manifest for the session; exclusive lock prevents two owners |
| `room-proof-<tag>.json` | observer → adapter | Current WIRES-X room and connection key |
| `progress-<tag>.json` | adapter → status/UI | 1 s status snapshot, including active YSF destination |
| `stop-<tag>.flag`, `observer-stop-<tag>.flag` | supervisor → children | Stop requests |
| YSF apply requests (`YsfApplyStore`) | config editor → adapter | Live YSF room change; see `docs/LIVE-YSF-APPLY.md` |
| `last-controller-error.json` | supervisor → UI | Fixed error code from the last failed action |
| `discovery-name-backup.json` | supervisor | Original port friendly names, restored on stop/recovery |

`BridgeStatus.ps1` (run by the UI as a long-lived `-Watch` helper via `BridgeStatusWorker`) turns these files and process state into the display state; `StartupIntegration.ps1` manages sign-in startup; `InstallerGuard.ps1` refuses install/uninstall while a bridge is active.

A process is only ever treated as "ours" by its full identity: PID, start time, station root and tag (`Identity`/`Matching`). Never match by name or PID alone.

While running, the supervisor renames the two ports' registry `FriendlyName` values so WIRES-X discovers the virtual port as the HRI-200. It records intent in `owner.json` before each write and restores on cleanup. A surviving `owner.json` after a crash blocks the next start until `-Recover` (`Invoke-InterruptedBridgeRecovery`) verifies that nothing is alive and restores the names.

## Conventions and constraints

- **C# 5 only.** The Framework compiler rejects string interpolation, `?.`, `nameof`, expression-bodied members and `out var`. Warnings are errors.
- **Match the existing dense style** in the file being edited (multiple statements per line, minimal whitespace, comments only for the reason behind a safeguard). Don't reformat.
- **PowerShell 5.1 only**, no PowerShell 7 syntax. Comparisons on identifiers and paths use the case-sensitive operators (`-ceq`, `-cmatch`) deliberately.
- **`WIRESX-to-YSF-Brtidge` is the real data directory name**, typo included, in `PublicRuntime.ps1`, `BridgeConfigEditor.cs` and `LauncherForm.cs`. Renaming it orphans every installed station.
- **Station data writes go through `Assert-DataPath`**, which confines paths to the station root and rejects reparse points. Writes are atomic (`.pending` file, then move/replace).
- **Errors are fixed codes**, e.g. `throw 'ExistingAdapter'`. The supervisor strips them to `[A-Za-z0-9,]` and the launcher maps codes to user text; add the mapping in `LauncherForm.cs` when adding a code. Never put callsigns, endpoints, command lines or profile contents into errors, logs or diagnostics, and never store voice payloads.
- **Never commit station data.** `.gitignore` excludes `station.json`, `bridge-config.json`, `private-baseline/`, proofs, flags and logs. Tests use synthetic identities (`TEST1/WX`, `COM101`…) and isolated fixture roots; keep it that way.
- **The supported `Wires-X.exe` (2.0.1.0) is pinned by SHA256** in three places: `PublicRuntime.ps1`, `BridgeSupervisor.ps1`, `observe-room-extended.ps1`.
- **Licence files are enforced by the build**, even with `-SkipTests`. `LICENSE` must hash to the unmodified GPLv3 text; `vendor\com0com\LICENSE.txt`, `ReadMe.txt` and the source zip must match `vendor\com0com\hashes.json`; `THIRD_PARTY_NOTICES.md` must keep the Yaesu non-affiliation paragraph and the separate-com0com-GPL paragraph.

### Changes that touch several files

- **New runtime script:** add it to the `$scripts` list in `build.ps1` and to both the install (`File`) and uninstall (`Delete`) lists in `installer/installer.nsi`. The installer lists files explicitly.
- **Version bump:** `src/AssemblyInfo.cs` (file and informational version), `installer/installer.nsi` (`VERSION`, `VIProductVersion`, `FileVersion`, and the `docs/RELEASE-alpha.N.md` entries in both lists), `README.md` (heading and download links), `docs/VERIFICATION.md`, and a new `docs/RELEASE-alpha.N.md`.
- **Releases are append-only.** Never overwrite a published tag or download. Alpha.11 and earlier remain MIT-licensed; do not restate their licence.

## Reference docs

- `docs/DEVELOPMENT.md`: build and packaging detail.
- `docs/C4FM-METADATA-PROFILES.md`: FT/FN frame profiles and identity fields the voice engine emits.
- `docs/LIVE-YSF-APPLY.md`: live reflector switch sequence and safeguards (`LiveYsfLink`).
- `docs/VERIFICATION.md`: what the automated suites do and do not establish. Software tests use fixtures; they are not evidence of on-air behaviour, and docs here are careful not to claim otherwise.

## Agent skills

### Issue tracker

Issues live in GitHub Issues on the personal fork `arakasi1/wiresx-2-ysf-bridge` (remote `github`), never in M5LEE's upstream tracker. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root, created lazily. See `docs/agents/domain.md`.

`CLAUDE.md`, `docs/agents/`, `GLOSSARY.md`, `GLOSSARY-MAP.md` and `docs/adr/` belong to the personal fork only. Commit them there (remote `github`), and keep them out of anything sent upstream to M5LEE: branch upstream pull requests from `origin/main`, not from the fork's `main`.
