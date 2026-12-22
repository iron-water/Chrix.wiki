# FuFuCode Integration

[简体中文](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · Architecture](https://github.com/iron-water/Chrix/wiki/Architecture)

With P2 (`7ee3e8d`), the legacy in-tree patch templates (`integrations/FuFuCode/`) were **removed** and replaced by the generic [`provider-v1`](https://github.com/iron-water/Chrix/blob/main/api/provider-v1/README.md) extension contract. The Chrix adapter now lives in the FuFuCode host checkout under `ext/chrix/` and talks exclusively to `chrixd` through [`Chrix.Sdk`](https://github.com/iron-water/Chrix/blob/main/sdk/dotnet/README.md) (Machine API v1).

## Architecture & extension boundary

- **Per-session provider selection**: FuFuCode loads `IWorkspaceForkProvider` (`Name = "chrix"`) and `ISessionSandboxExecutionService` (`ProviderId = "chrix"`) as collection slots from `ext/chrix/`. Ordinary unbound sessions keep their existing host runner; bound Chrix sessions route `run_command` to the pinned guest instance via `[guestShell, "-c", originalCommand]` and **fail closed** (never fall back to the host) when the binding is stale, unloaded, or unavailable.
- **Instance identity guard**: every bound execution, file operation, mount, and cleanup passes `expectedId` (`Machine.instanceId`), rejecting delete/recreate races with `-32005`.
- **Workspace projection (not 9P)**: the guest worktree is authoritative; `fs.mount` projects `guestRoot` onto the host's managed NTFS `ViewRoot` (ProjFS or CloudFiles) and validates both identities before marking the workspace `Ready`. It supports checkpoints, restores, and guest-side `GitCandidate` enumeration.
- **Shared management UI**: the FuFuCode workspace page embeds the exact same Avalonia `ChrixManagementView` from [`ui/Chrix.Ui`](https://github.com/iron-water/Chrix/blob/main/ui/Chrix.Ui/README.md) with `IChrixWorkspacePolicy` (and `audio = null`, so extensions cannot touch standalone Desktop audio ops).
- **Non-Windows hosts**: report the Chrix provider unavailable without touching `Chrix.Sdk`.

## Lock registry keys (default `Free`)

[`api/provider-v1/contract.json`](https://github.com/iron-water/Chrix/blob/main/api/provider-v1/contract.json) declares **21 lock keys** managed by FuFuCode's existing lock store (all default to `Free`, governed by global/project/session layers):

- **Machine**: `chrix.machine.arch`, `chrix.machine.cpus`, `chrix.machine.image`, `chrix.machine.live`, `chrix.machine.ramMiB`
- **Resources & grants**: `chrix.shares`, `chrix.ports`, `chrix.network.egress`, `chrix.hostCommands`, `chrix.sharedMemory`, `chrix.computeBridge`
- **Events & budgets**: `chrix.events.enabled`, `chrix.events.writePrefixes`, `chrix.events.retentionSeconds`, `chrix.budget.cpuTimeNs`, `chrix.budget.memoryBytes`, `chrix.budget.retiredInstructions`, `chrix.budget.diskWriteBytes`, `chrix.budget.networkRxBytes`, `chrix.budget.networkTxBytes`, `chrix.budget.onExceed`

Daemon bootstrap/endpoints, elevation/WinTun/secret material, raw grant definitions, Docker contexts, graphics/clipboard/audio, and whole-machine replay remain **outside** agent settings.

## Running FuFuCode FUI inside Chrix Terminal

Alongside the `provider-v1` extension, [`tools/chrix-terminal.ps1`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-terminal.ps1) supports running FuFuCode's Linux `.NET 11` terminal UI (`fui` + `FumoHost`) directly inside Windows Terminal via ConPTY:

- **Redacted Magpie gateway sync**: reads `%LOCALAPPDATA%\FuFuCode\chrix-magpie-sync.json` (falling back to `settings.json` `Magpie` section), strips secrets and model choices, rewrites loopback URLs to `host.chrix.internal`, and merges atomically (`0600`) into guest `~/.local/share/FuFuCode/settings.json` while preserving guest-chosen models (`-NoMagpieSync` to disable).
- **Incremental `linux-x64` FUI auto-sync**: checks guest `/opt/fufucode-fui/.current` against host `C:\CustomPrograms\FuFuCode\fui-linux\current.txt` (override via `-FuiLinuxRoot` or `CHRIX_FUI_LINUX_ROOT`; `-NoFuiSync` to disable). Matching versions skip transfer completely; new versions stream as `.tar.gz` via `chrix upload` and atomically swap `/opt/fufucode-fui/current` and `/usr/local/bin/{fui,FumoHost}`, retaining the previous version for rollback.

## Contract & end-to-end verification

```powershell
# Offline contract & wire-readiness checks
python -B api/provider-v1/check_contract.py --require-wire-readiness

# End-to-end FuFuCode provider test (amd64 / arm64)
python -B -u tests/provider-v1/e2e/run.py --bundle $bundle --arch amd64
python -B -u tests/provider-v1/e2e/run.py --bundle $bundle --arch arm64 --manifest $arm64GitManifest

# ConPTY terminal launch + Magpie/FUI auto-sync test
python -B -u tests/linux-apps/f04_fui_launch_test.py --runtime $rt --assets $assets
```

Local `rc14p` acceptance verified both **amd64 and ARM64** inside real `FumoHost` (branch creation, 140-file enumeration, last-page readback, bound command routing, unbound host routing, locked CPU refusal, unload fail-closed, 11 microkernel checks, 9 extra vectors, and 12 consecutive pre-dispatch cancellations). ARM64 minimal images require a Git template prepared via [`tests/provider-v1/e2e/arm64_git.py`](https://github.com/iron-water/Chrix/blob/main/tests/provider-v1/e2e/arm64_git.py).
