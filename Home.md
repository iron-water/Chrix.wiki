# Chrix

[简体中文](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [Next · Getting started](https://github.com/iron-water/Chrix/wiki/Getting-Started)

Chrix runs an adapted Linux kernel, Linux programs, containers, and GUI applications in Windows user space without enabling hardware virtualization. Each native environment runs its kernel and guest CPU engine inside a zero-capability Windows x64 AppContainer Worker. A single per-user daemon (`chrixd`) owns machine registration and lifecycle state over [Machine API v1](https://github.com/iron-water/Chrix/blob/main/api/machine-v1/README.md). No WSL, Hyper-V, Windows Hypervisor Platform (WHP), or ring-0 Chrix kernel driver is required. [Repository README](https://github.com/iron-water/Chrix/blob/main/README.md)

This wiki reflects baseline commit [`7ee3e8d`](https://github.com/iron-water/Chrix/commit/7ee3e8d434ef9e6a85d0c55ae6114a29608833ba) (`feat: deliver Chrix product layer P0-P8 (rc14/rc14p)`, December 23, 2026 UTC+8). The scope is **trusted local development workloads**. The Git repository contains source, contracts, and test harnesses; booting Linux requires a matching runtime package and guest image assets. [Build input specification](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md)

## Where to start

- **Have a runtime?** Follow [Getting Started](https://github.com/iron-water/Chrix/wiki/Getting-Started) (or launch via `tools/chrix-terminal.ps1` in Windows Terminal).
- **Building from source?** Go to [Build and Test](https://github.com/iron-water/Chrix/wiki/Build-and-Test).
- **Already running a guest?** Connect via [CLI, SDKs & MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK), branch live memory in [Live Machine](https://github.com/iron-water/Chrix/wiki/Live-Machine), run containers with [Docker & Containers](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers), or open Linux windows with [Desktop & Linux Apps](https://github.com/iron-water/Chrix/wiki/Desktop-and-Linux-Apps).

## Documentation map

| Page | What it covers |
| --- | --- |
| [Getting Started](https://github.com/iron-water/Chrix/wiki/Getting-Started) | First offline amd64 boot, `chrixd`, Windows Terminal launcher, `--init systemd`, and live mode. |
| [CLI, SDKs and MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK) | Machine API v1 (`openrpc.json`), `.NET 11` / Python / Node.js / Browser SDKs, MCP, egress proxy, compute bridge, and capsules. |
| [Live Machine](https://github.com/iron-water/Chrix/wiki/Live-Machine) | amd64 & ARM64 live checkpoint/fork/restore, 9P shares, port publishing, grant rebinding, cancellation, and cold CoW branching. |
| [Docker and Containers](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers) | Dual endpoints: `chrix-engine` (guest `dockerd` over vsock `2:4045`) and `chrix` (isolated containerd/BuildKit/Compose/templates). |
| [Desktop and Linux Apps](https://github.com/iron-water/Chrix/wiki/Desktop-and-Linux-Apps) | Avalonia `Chrix.Ui` & `Chrix.Desktop`, Wayland/XWayland (`2:4044`), WASAPI audio (`2:4046`), and opt-in VirGL (`2:4047`). |
| [Telemetry and Replay](https://github.com/iron-water/Chrix/wiki/Telemetry-and-Replay) | Kernel events (`events-v1`), cgroup v2 `EXE1`/`EXA1`/`EXA2` task accounting & budgets, and single-vCPU whole-machine replay. |
| [FuFuCode Integration](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration) | `provider-v1` extension in FuFuCode `ext/chrix/`, 21 lock keys, workspace projection, and Terminal Magpie/FUI sync. |
| [Architecture](https://github.com/iron-water/Chrix/wiki/Architecture) | Single-owner control plane, Broker/Worker isolation, W0–W5 execution core, kernel hardening, vsock map, and P0–P8 overview. |
| [Build and Test](https://github.com/iron-water/Chrix/wiki/Build-and-Test) | Toolchains, packaging, contract checks, live/Docker/UI/replay suites, and `rc14`/`rc14p` local validation record. |
| [Performance](https://github.com/iron-water/Chrix/wiki/Performance) | `rc14` npm vs WSL2, `agent-ops`, Postgres template cold vs restore, ARM64 matrix, `568690b` fork/npm, and M0→M2 counters. |
| [Security and Limitations](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations) | Process isolation, SecretVault/Egress, kernel gates, open findings, unclosed release gates, and `APACHE2.0NC-1.0` terms. |
| [FAQ](https://github.com/iron-water/Chrix/wiki/FAQ) | Common questions about virtualization, architectures, Docker contexts, GUI/audio, FuFuCode, replay, and licensing. |

## Runtime paths

| Path | Scope at `7ee3e8d` |
| --- | --- |
| **Windows x64 with an amd64 guest** | Primary development path: Ubuntu 26.04.1 (glibc 2.43), Alpine (musl), Node/npm, optional `--init systemd`, SMP (1–8 vCPUs), up to 8192 MiB RAM, live recovery, dual Docker modes, Wayland/XWayland, WASAPI audio, opt-in VirGL, kernel events, cgroup v2 task budgets, and single-vCPU offline replay. |
| **Windows x64 with an ARM64 guest** | Feature-parity track: Ubuntu, Alpine, Debian, in-guest containers, both Docker endpoints, FuFuCode `provider-v1`, and live checkpoint/fork/restore (exercised at 2 vCPUs / 4096 MiB). No performance-parity target; guest GUI is untested; Windows on Arm host is unsupported. |
| **Browser and portable Node (Wasm)** | Separate software backend with an ARM64 Wasm interpreter, OPFS/local storage, subset `initialize({major:1})` handshake, and its own snapshot format (not interchangeable with Windows Workers). |

## Release status

`rc14`/`rc14p` completed local contract, daemon, dual-arch live recovery, dual Docker, FuFuCode `provider-v1`, Desktop/Wayland/XWayland/audio/VirGL, and telemetry/budget checks. **Full sign-off remains open:** live Docker Desktop coexistence has not been tested (no Desktop context on the test host), the initial `rc14p` whole-machine replay hit one final guest RAM mismatch (20 subsequent runs across 4 new recordings passed, root cause open), and formal G5 performance qualification, clean-host verification without virtualization, independent security review, and license/redistribution review remain open. [Security and Limitations](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations#open-gates)
