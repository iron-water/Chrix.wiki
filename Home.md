# Chrix

[简体中文](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [Next · Getting started](https://github.com/iron-water/Chrix/wiki/Getting-Started)

Chrix runs an adapted Linux kernel and Linux programs in Windows user space. In each native environment, the kernel and guest execution engine share a Windows x64 Worker process. The Linux kernel handles Linux system calls, filesystems and process scheduling. A Windows broker manages the environment, devices and access to host resources. The native runtime runs as a regular Windows application without Hyper-V, Windows Hypervisor Platform (WHP), WSL or a kernel driver. [Repository README](https://github.com/iron-water/Chrix/blob/main/README.md)

This wiki describes development commit `568690b` (`feat: unify native execution core and live machine recovery`, December 20, 2026 UTC). The amd64 path and W0–W5 execution-core changes were built and exercised locally. Use this baseline for **trusted local development workloads**. The source repository provides build scripts and test fixtures. A bootable guest requires separately prepared runtime and image assets. [Build input specification](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md)

## Where to start

**Have a runtime?** Start with [Getting started](https://github.com/iron-water/Chrix/wiki/Getting-Started). **Have a checkout?** Follow [Build and test](https://github.com/iron-water/Chrix/wiki/Build-and-Test). **Already running a guest?** Try [a command from your application](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK) or [fork an in-memory task](https://github.com/iron-water/Chrix/wiki/Live-Machine).

| Page | What it covers |
| --- | --- |
| [Getting Started](https://github.com/iron-water/Chrix/wiki/Getting-Started) | Run a first offline amd64 environment with a prepared runtime. |
| [CLI, SDKs and MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK) | Run a command from PowerShell, Python, Node.js or an MCP client and check output bytes. |
| [Architecture](https://github.com/iron-water/Chrix/wiki/Architecture) | Follow a system call through the Worker, understand the checked execution engine and see what changed in W0–W5. |
| [Live Machine](https://github.com/iron-water/Chrix/wiki/Live-Machine) | Checkpoint, fork and restore guest state and run cancellable guest commands. |
| [Build and Test](https://github.com/iron-water/Chrix/wiki/Build-and-Test) | Build the CLI and Worker, prepare matching assets and choose tests for the behavior you want to verify. |
| [Security and Limitations](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations) | Understand host grants, checkpoint handling and the remaining acceptance gates. |
| [FuFuCode Integration](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration) | Set up the opt-in workspace and command adapters in a compatible FuFuCode checkout. |
| [Performance](https://github.com/iron-water/Chrix/wiki/Performance) | Read paired timings, child readiness, working sets and private commit. |
| [FAQ](https://github.com/iron-water/Chrix/wiki/FAQ) | Find answers about runtime dependencies, guest architectures, snapshots and release status. |

## Runtime paths

| Path | Scope at `568690b` |
| --- | --- |
| **Windows x64 with an amd64 guest** | Main development path. Verified workloads include Ubuntu 26.04.1 amd64 with glibc 2.43 and pinned Alpine user space. The development runtime boots with Chrix init by default. Compatible Ubuntu assets support an explicit `--init systemd` boot. The runtime supports checked translation, one to eight vCPUs and up to 8 GiB of configured guest RAM, subject to host admission. Live checkpoint, fork and restore are available on this path. |
| **Windows x64 with an ARM64 guest** | Secondary path using the maintained ARM64 execution engine and matching assets. Ubuntu, Alpine and Debian workloads have been exercised. Use cold disk snapshots and branches. Live restore is unavailable for ARM64 guests. |
| **Browser and portable Node Wasm** | Separate software backend with an ARM64 guest interpreter, its own devices and its own checkpoint format. Browser persistence uses the origin-private file system. |

See [Architecture](https://github.com/iron-water/Chrix/wiki/Architecture) for execution and storage boundaries. [Software test inputs](https://github.com/iron-water/Chrix/blob/main/tests/software/README.md) · [Browser backend](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md)

## Release status

The development record includes local boot, translation, SMP, large-memory, live recovery and FuFuCode checks. The full G5 performance matrix, clean Windows acceptance with virtualization disabled, independent security review, and dependency, license and redistribution review remain open. [Security and Limitations](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations#open-gates) · [Build and Test](https://github.com/iron-water/Chrix/wiki/Build-and-Test#local-validation-record)
