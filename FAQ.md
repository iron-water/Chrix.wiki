# FAQ

[简体中文](https://github.com/iron-water/Chrix/wiki/FAQ-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md)

## Does running Chrix require WSL, Hyper-V, or a kernel driver?

No. The Windows x64 native runtime runs as a user-space application without WSL, Hyper-V, WHP, or a ring-0 Chrix driver. Building the Linux kernel and guest images can use a Linux/WSL build host. Formal clean-host verification with virtualization disabled remains open.

## Who owns machine state and handles Linux syscalls?

`chrixd` is the single owner of machine registration and lifecycle state over [Machine API v1](https://github.com/iron-water/Chrix/blob/main/api/machine-v1/README.md). Inside each Worker process, the adapted Linux kernel handles real Linux syscalls; the execution engine runs user code and passes syscalls, faults, and interrupts to the kernel.

## Does ARM64 support live checkpoint, fork, and restore now?

Yes. With P1 and P8 (`7ee3e8d`), both **amd64 and ARM64** guests support live checkpoint, fork, restore, writable 9P shares, port publishing, and grant rebinding. ARM64 live recovery has been exercised locally at 2 vCPUs / 4096 MiB (using a Windows x64 host and ARM64 guest assets). ARM64 has no performance-parity target, and Windows on Arm hosts remain unsupported.

## Why are there two Docker contexts (`chrix-engine` and `chrix`)?

They represent two different state owners and never share state or silently fall back to each other: `chrix-engine` proxies to a real `dockerd` inside an engine machine (vsock `2:4045`), while `chrix` is a host-managed isolated container runtime (`containerd`/EROFS/BuildKit/Compose DNS/Ryuk) with pre-warmed container template reuse. Neither replaces Docker Desktop's default `docker_engine` pipe. [Docker and Containers](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers)

## Can Chrix run Linux GUI applications and audio?

Yes on amd64 with explicit opt-in leases. Wayland and XWayland apps (`foot`, GTK3, Firefox local pages, `xterm`) run over vsock `2:4044` using checked chunked pixel copies and opt-in UTF-8 clipboard. PulseAudio/PipeWire-Pulse audio bridges to Windows WASAPI over vsock `2:4046` inside standalone `Chrix.Desktop`, and a limited opt-in VirGL path sits on `2:4047`. ARM64 guest GUI is untested. [Desktop and Linux Apps](https://github.com/iron-water/Chrix/wiki/Desktop-and-Linux-Apps)

## What happened to `integrations/FuFuCode/`?

It was removed in `7ee3e8d` and replaced by the generic [`provider-v1`](https://github.com/iron-water/Chrix/blob/main/api/provider-v1/README.md) extension loaded from `ext/chrix/` in FuFuCode. It uses `Chrix.Sdk` against `chrixd`, adds 21 lock keys (all defaulting to `Free`), and projects guest worktrees over NTFS ProjFS/CloudFiles. [FuFuCode Integration](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration)

## Is kernel event tracing or replay enabled by default?

No. Kernel event capture (`events-v1`) is opt-in and redacts paths, command lines, IPs, and secrets before queuing. Whole-machine deterministic replay (`replay.*`) is a separate single-vCPU offline backend (not an event log). See [Telemetry and Replay](https://github.com/iron-water/Chrix/wiki/Telemetry-and-Replay) for the open root-cause note on the first `rc14p` replay RAM mismatch.

## How are API keys kept out of the guest?

Use `chrix secret set NAME` (DPAPI `SecretVault`) with `--egress-policy` (`SecretEgressProxy`) so credentials stay inside Broker memory and are injected selectively on matched HTTPS requests. [CLI, SDKs and MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK#secret-injecting-egress-proxy)

## Can I run Chrix straight from a Git clone?

You can build the CLI, Worker, `.NET` SDK, and `Chrix.Desktop` and run `tools/product-contracts.py` right from the clone with .NET 11 SDK and Python. Booting Linux also requires matched compiled kernel DLLs and guest image assets. [Build and Test](https://github.com/iron-water/Chrix/wiki/Build-and-Test)

## What license does Chrix use?

The root [`LICENSE`](https://github.com/iron-water/Chrix/blob/main/LICENSE) is custom `APACHE2.0NC-1.0` (includes an Anthropic exclusion in section 10). Check individual SPDX headers, [`COPYING`](https://github.com/iron-water/Chrix/blob/main/COPYING), and third-party notices for assembled packages and guest images.
