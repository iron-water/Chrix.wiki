# Architecture

[简体中文](https://github.com/iron-water/Chrix/wiki/Architecture-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · Build and test](https://github.com/iron-water/Chrix/wiki/Build-and-Test)

## Layered system architecture (`7ee3e8d`, P0–P8)

```text
Clients: CLI · MCP · .NET/Python/Node SDKs · Chrix.Desktop / Chrix.Ui · FuFuCode ext/chrix · Docker CLI
   │
   ▼  CurrentUserOnly named pipes: chrix-<SID> (Machine API v1) | chrix-engine-<SID> | chrix-docker-<SID>
chrixd (product/Daemon) — single owner of machine catalog, capabilities, events, Docker endpoints
   │
   ▼  Internal per-machine broker IPC (non-public)
Broker (product/Broker.cs) — admission, leases, 9P, SecretVault/EgressProxy, ComputeBridge, DPAPI checkpoints
   │
   ▼  Private resource channel + virtio-vsock (4040–4047)
Worker (native/g3, zero-cap AppContainer) — native shim, adapted Linux PE kernel, virtio devices, CPU engine
```

- **Control plane (`chrixd`, P0)**: owns machine registry, capability handshake, `instanceId`/`expectedId` checks, single-use raw stream pipes, event log suffix, and both Docker facades (`product/Docker/`).
- **Broker**: enforces host policy, owns disk overlays, 9P shares (anchored root handles with volume + 128-bit file ID), IPv4 port forwards, DPAPI `SecretVault` + selective TLS `SecretEgressProxy`, `HostComputeBridge`, `RangeImageStore`, `Capsule`, and live checkpoint/restore storage.
- **Worker**: runs the adapted Linux kernel (built via Kbuild and packaged as a Windows x64 PE DLL) inside a zero-capability Windows AppContainer with Job limits. SMP uses real Windows threads with per-vCPU state; managed code accesses guest RAM solely through checked APIs (`AllowUnsafeBlocks=false`) on normal managed thread stacks, never via direct kernel→C# callbacks.

## Private `virtio-vsock` port map (`native/g3/managed/Vsock.cs`)

| Port | Role |
| ---: | --- |
| `4040` | Control & guest agent (`CHRXACT1` kernels restrict guest→host connect to init-ns `CAP_SYS_ADMIN`) |
| `4041` | Authorized host commands |
| `4042` | Bounded shared memory (`ShmStore`, JSON + `"CSHM"` 192 KiB binary frames) |
| `4043` | Local compute bridge (`"CBIO"` 48 KiB streaming frames) |
| `4044` | Wayland / XWayland display relay (`CWLD` v1) |
| `4045` | Private Docker engine relay (`chrix-engine` HTTP/1.1 → guest `dockerd`) |
| `4046` | Audio relay (`AUD1` v1 → Windows WASAPI) |
| `4047` | Opt-in finite VirGL path |

## Execution core & kernel milestones

The amd64 engine ([`native/x64/`](https://github.com/iron-water/Chrix/blob/main/native/x64/)) translates guest code into checked W^X host code via [`tools/aot/aot_dynjit.h`](https://github.com/iron-water/Chrix/blob/main/tools/aot/aot_dynjit.h) with a software MMU, frame-generation SMC checks, lazy XMM/YMM sync, shim-Fiber fast bridges, per-mm `chrix_tlb_gen` coherent ASIDs, and an optional broker cache ([`jitcache-broker.hpp`](https://github.com/iron-water/Chrix/blob/main/native/g3/jitcache-broker.hpp)). The C# interpreter, IL blocks, HostMath, and offline AOT remain available as fallbacks.

- **W0–W5 (unified native core)**: shared register/vCPU state, executable mapping hints, persistent translation cache, 64-bit physical RAM offsets (amd64 ceiling up to **8192 MiB**), and `KW_PARK` live checkpoint/fork/restore.
- **P4–P5 engine & I/O optimizations**: packed FMA3/F16C/VGATHER/VEX AES-NI/AVX2 inlining, 14-slot XMM/YMM regcache, checked Slab-0 `REP MOVS/STOS`, 4c–8c SMP compile-lock/TLB relief, handle-relative 1 MiB 9P I/O, zero-LOH `virtio-blk` batching (`--disk-cache durable|unsafe`), event-driven RX doorbell wakeup, and whole-page `jitcache` batching.
- **Kernel hardening & capabilities**: x86-64 `containers` profile (`cgroup v2`, namespaces, `OVERLAY_FS`, `VETH`/`BRIDGE`, `nftables`), **Landlock v11**, full BPF syscall verifier (no BPF JIT), fixed x86-64 `seccomp` ABI (`AUDIT_ARCH_X86_64`), gated `io_uring` (three-layer switch: compile-time `CHRIX_IO_URING`, boot `chrix.io_uring=`, sysctl; rejects `SQPOLL`/`NO_MMAP`/`IOPOLL`/`ZCRX`), `CHRXEVT1` bounded event batches, and `CHRXACT1` cgroup v2 task accounting.

## P0–P8 product-layer map

| Item | Component | Key files |
| --- | --- | --- |
| **P0** | `chrixd` & Machine API v1 + SDKs | `product/Daemon/`, `api/machine-v1/`, `sdk/{dotnet,python,js,browser}/` |
| **P1** | Live shares, ports & grants | `api/live-v1/`, `product/Live{Grants,Metadata,Ports}.cs`, `product/HotMachineStore.cs` |
| **P2** | FuFuCode `provider-v1` extension | `api/provider-v1/`, `tests/provider-v1/` (runtime in FuFuCode `ext/chrix/`) |
| **P3** | Docker Engine (`chrix-engine`) | `api/docker-v1/`, `product/Docker/Engine/` |
| **P4** | Isolated Docker (`chrix`) | `product/Docker/Isolated/` |
| **P5** | Desktop UI (`Chrix.Ui` & `Chrix.Desktop`) | `ui/Chrix.Ui/`, `ui/Chrix.Desktop/` |
| **P6** | Wayland, XWayland, audio & VirGL | `api/{wayland,audio}-v1/`, `ui/Chrix.{Wayland,Audio}/`, `product/VirglRuntime.cs` |
| **P7** | Events, budgets & deterministic replay | `api/events-v1/`, `product/Replay*.cs`, `native/g3/event-task.h`, `tests/telemetry/` |
| **P8** | ARM64 parity layer | `native/g2/arm64/`, `product/HotMachineStore.cs` (machine `183`) |

## ARM64 & Wasm boundaries

- **ARM64 on Windows x64** runs the maintained managed engine with separate ARM64 assets and PE kernel (`worker/chrix-kernel.dll`, machine `183`), now with live recovery, both Docker endpoints, and `provider-v1` parity (no performance-parity target; Windows on Arm host unsupported).
- **Wasm (Browser & portable Node)** runs a separate ARM64 Wasm kernel and interpreter using OPFS/local storage and its own snapshot format, answering `initialize({major:1})` with the Wasm capability subset.
