# Build and Test

[简体中文](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · Performance](https://github.com/iron-water/Chrix/wiki/Performance)

Run commands from the Chrix repository root on Windows x64. Reference baseline: [`7ee3e8d`](https://github.com/iron-water/Chrix/commit/7ee3e8d434ef9e6a85d0c55ae6114a29608833ba).

## Toolchains & inputs

| Tool / input | Role |
| --- | --- |
| **.NET SDK `11.0.100`** | Pinned in [`global.json`](https://github.com/iron-water/Chrix/blob/main/global.json). Targets `net11.0` x64. |
| **MSVC x64 & Windows SDK** | Native launcher, Worker shim, and support DLLs (C17 / C++20). |
| **Go `1.27.0`** | Optional network helper (`native/g3/net/go.mod`). Offline builds need the local Go module cache. |
| **Python 3.11+** | Contract checks, asset builders, and test runners. |
| **Avalonia `12.1.3`** | NuGet dependency for `Chrix.Ui` and `Chrix.Desktop` (local cache for offline builds). |
| **Kernel & image inputs** | Booting Linux requires matched PE guest kernel DLL(s), initramfs, root image, and blank ext4 overlay. |

## Build without guest assets

```powershell
dotnet build product/Chrix.csproj -c Release
dotnet build native/g3/managed/Chrix.Worker.csproj -c Release
dotnet build sdk/dotnet/Chrix.Sdk.csproj -c Release
dotnet build ui/Chrix.Desktop/Chrix.Desktop.csproj -c Release
dotnet run --project tests/live/codec/HotSnapshotCodec.Tests.csproj -c Release
python -B tools/product-contracts.py
```

`tools/product-contracts.py` validates all frozen contracts under `api/` and runs the zero-dependency fake server suite (`76` OpenRPC methods, `216` schemas, `1` notification, `21` provider lock definitions, `49` isolated Docker routes, `73` live vectors, `90` event vectors, `100/100` fake checks).

## Assemble a bootable runtime

1. Build guest kernel PE DLL(s) with `CHRIX_ISA=amd64` (or `arm64`) via [`tools/chrix-kernel.sh`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-kernel.sh) in a Linux/WSL builder with the pinned Linux tree and Kbuild/LLVM.
2. Prepare guest image assets and `manifest.json` via [`tools/chrix-ubuntu-amd64.py`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-ubuntu-amd64.py), [`tools/chrix-amd64-alpine.py`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-amd64-alpine.py), or [`tools/chrix-arm64-assets.py`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-arm64-assets.py).
3. Assemble using [`tools/chrix-build.ps1`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-build.ps1) (add `-Arm64Kernel` for ARM64, `-WithNetwork` for the Go helper, `-RequireComplete` to enforce completeness):

```powershell
.\tools\chrix-build.ps1 -Out '.work/runtime-amd64' `
  -Kernel 'C:\chrix-inputs\x64\chrix-kernel.dll' `
  -Assets 'C:\chrix-inputs\amd64\manifest.json' -RequireComplete
```

For self-contained offline bundles with inventory pinning and third-party notices, see [`tools/chrix-bundle.ps1`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-bundle.ps1) and [`tests/public-build/inputs.md`](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md).

## Focused verification suites

```powershell
# Static safety-boundary scan + 2 main Release builds (uses local docs baseline)
python -B -u tools/verify.py fast --build

# Machine API v1 & SDK suites (fake by default; pass --pipe default for live chrixd)
python -B -u tests/machine-v1/contract_test.py
python -B -u tests/sdk/python_machine.py
node tests/sdk/machine.mjs

# Live recovery (amd64 and ARM64 4 GiB)
python -B -u tests/live/live_machine_test.py --cli "$b/chrix.exe" --arch amd64
python -B -u tests/live/live_machine_test.py --cli "$b/chrix.exe" --arch arm64 --cpus 2 --ram 4096
python -B -u tests/live/busy_fork.py --cli "$b/chrix.exe" --cpus 4 --ram 512 --out .work/busy-4c-512.json

# FuFuCode provider-v1 E2E & Windows Terminal ConPTY suite
python -B -u tests/provider-v1/e2e/run.py --bundle $b --arch amd64
python -B -u tests/linux-apps/f04_fui_launch_test.py --runtime $b --assets "$b/assets/amd64/manifest.json"

# Single-vCPU whole-machine deterministic replay (with tamper negative checks)
python -B -u tests/replay/real.py --bundle $b --assets "$b/assets/amd64/manifest.json" --out .work/replay-out --playbacks 5
```

## `rc14` / `rc14p` local validation record

- **G1 Contracts**: 14 normalized JSON artifacts matched the frozen manifest; fake server `100/100` (`0` failed, `0` skipped); reduced/empty handshakes rejected event subscriptions with `-32003`.
- **G2 · P0 (`chrixd` & SDKs)**: `87` real-daemon cases passed (`85` main + `2` conditional on 30 s stream TTL and isolated Docker). Python, Node.js, and `.NET` SDKs, CLI, MCP, persistent sessions, Worker cleanup, and Wasm subset handshake passed.
- **G3 · P1 / P8 (Live)**: amd64 and ARM64 (2c / 4096 MiB) passed checkpoint, fork, restore, cancel, corruption rejection, cold rollback, writable 9P shares, root-identity replacement refusal, port republishing, and grant rebinding.
- **G4 · P2 (FuFuCode)**: amd64 and ARM64 passed inside real `FumoHost` (branch, 140 files, bound/unbound routing, CPU lock refusal, unload fail-closed, 11 microkernel checks, 9 extra vectors, 12 consecutive cancels).
- **G5 · P3 & G6 · P4 (Docker)**: Both modes passed unmodified Testcontainers Postgres/Redis + Ryuk, Compose DNS isolation, persistent restarts, engine live fork, BuildKit digest equivalence, and Postgres template reuse (`183.688 s` → `26.444 s` / `25.523 s`). Live Docker Desktop coexistence remains untested.
- **G7 · P5 / P6 (UI, GUI, audio, VirGL)**: 9 Avalonia Headless pages + 33 real-service checks, tray/window smoke, Wayland (`foot`, GTK3, Firefox local page, XWayland `xterm`), PulseAudio/PipeWire WASAPI (`9,600` frames drained), and opt-in VirGL (`Mesa 26.0.8` 16×16 readback).
- **G8 · P7 (Events, budgets, replay)**: `kernel.exec` + `kernel.connect` on real `curl`, CPU/instruction budget pause/resume, parking durations (`5.5 / 8 / 9.5 s` → `5,768 / 8,181 / 9,654 ms`). Replay passed 20/20 across 4 new recordings after 1 unexplained initial `rc14p` final RAM mismatch (root cause open).
