# Architecture

[简体中文](https://github.com/iron-water/Chrix/wiki/Architecture-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · Build and test](https://github.com/iron-water/Chrix/wiki/Build-and-Test)

## The Windows native path

Each native environment runs its adapted Linux kernel and guest CPU engine in a single Windows x64 Worker process. Separate Windows processes can own or broker that Worker. Linux user processes are managed by Linux inside the Worker, so a Linux `fork()` creates Linux task state. The build scripts use Linux Kbuild and package the linked kernel as a Windows PE image. The guest architecture selects the Linux user ABI and the compatible engine. Both native guest kernel variants use an x64 Windows host build. [Kernel build](https://github.com/iron-water/Chrix/blob/main/native/g3/build-linux.sh) · [Guest ISA selection](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Broker.cs#L147-L176)

```text
Windows CLI, SDK or MCP client
  -> product broker     policy, instance identity, leases, storage, local IPC
  -> isolated Worker    native shim, Linux kernel, virtual devices, guest CPU engine
       Linux program -> checked instruction execution -> Linux syscall, fault or signal
```

- **Broker.** Holds environment and policy records, owns disk and host-resource access and checks requests against the active instance. Filesystems are presented through a read-only root and a writable overlay. Host directory shares, networking and optional host services are managed through explicit policy. [Broker code](https://github.com/iron-water/Chrix/blob/main/product/Broker.cs) · [Workspace code](https://github.com/iron-water/Chrix/blob/main/product/Workspace.cs)
- **Worker.** The native shim runs kernel code and joins vCPUs and devices at quiescent boundaries. SMP uses real Windows threads with per-vCPU state. The managed device model connects virtio block, console, 9P, network and vsock queues to the broker. [Native shim](https://github.com/iron-water/Chrix/blob/main/native/g3/shim-device.c) · [Device model](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/Virtio.cs)
- **Execution engine.** The amd64 engine decodes Linux userspace instructions and uses ahead-of-time (AOT) code or checked online dynamic translation (DynJIT) where available. The C# interpreter, managed IL blocks, fixed host arithmetic routines (HostMath) and frozen offline AOT artifacts remain available as reference or fallback paths. A system call hands control to the Linux kernel. The execution loop uses register state and bounded guest memory. It enters generated or precompiled host code through the execution engine. [Engine](https://github.com/iron-water/Chrix/blob/main/native/x64/Engine.cs) · [AOT bridge](https://github.com/iron-water/Chrix/blob/main/native/x64/Engine.Aot.cs) · [DynJIT](https://github.com/iron-water/Chrix/blob/main/tools/aot/aot_dynjit.h)

The amd64 development package starts Chrix init as the guest's PID 1 by default. A regular Ubuntu boot with compatible assets can select systemd explicitly with `--init systemd`. [Guest init selection](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/native/x64/ubuntu-boot.c#L316-L319) · [Boot Ubuntu with systemd](https://github.com/iron-water/Chrix/wiki/Getting-Started#boot-ubuntu-with-systemd)

## State and boundary rules

The amd64 native core owns the vCPU state, checked software MMU, translation lookaside buffer (TLB) and code-frame registry. Guest virtual addresses are translated through Linux page tables and checked for read, write and execute permissions against bounded physical RAM. Address-space and code-frame generations control reuse across mapping changes and self-modifying code. Each vCPU keeps its own handoff state, and the engine tracks shared physical frames across vCPUs. [Checked memory](https://github.com/iron-water/Chrix/blob/main/native/g2/managed/Memory.cs) · [Native execution tests](https://github.com/iron-water/Chrix/blob/main/tests/aot/test_native_core.py)

The kernel enters on native Windows Fibers. Managed code runs on a normal managed thread stack. A P/Invoke returns on the thread and stack that entered it, and the kernel does not call managed code directly. The managed execution code accesses guest memory through checked APIs with C# unsafe blocks disabled. [Worker project](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/Chrix.Worker.csproj) · [Native handoff](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/Program.cs)

`jit` selects the faster execution paths available to the active build and host. The amd64 path covers x86-64-v3 features such as AVX2, FMA, BMI and XSAVE on suitable hosts with a matching kernel. Older CPUs can expose a smaller guest feature set. A missing or incompatible translator can leave a legacy path active. Check the guest feature set and execution counters when reproducing a test. [AMD64 feature and ABI code](https://github.com/iron-water/Chrix/blob/main/native/x64/abi.py) · [AOT selection](https://github.com/iron-water/Chrix/blob/main/native/x64/Engine.Aot.cs)

## W0–W5 execution-core milestones

These milestones describe the execution-core changes included in `568690b`.

| Milestone | Implementation and scope |
| --- | --- |
| **W0 · Baseline** | Established workload measurements, retained reference engines and set differential and oracle-vector checks for later changes. [Benchmark fixture](https://github.com/iron-water/Chrix/blob/main/tests/npm-install/README.md) · [AMD64 execution tests](https://github.com/iron-water/Chrix/blob/main/tests/x64/Arithmetic.csproj) |
| **W1 · Shared native state** | Unified amd64 register and vCPU state, permission-checked translation and physical code-frame tracking around the native core. Legacy execution paths remain available and are covered by regression tests. [Execution engine](https://github.com/iron-water/Chrix/blob/main/native/x64/Engine.Aot.cs) · [Native-core tests](https://github.com/iron-water/Chrix/blob/main/tests/aot/test_native_core.py) |
| **W2 · Executable mapping hints** | Linux sends bounded mapping, protection and unmap hints to invalidate affected ranges or schedule translation. Permission, address-space and frame-generation checks still govern code reuse when a hint is absent or stale. [Kernel integration](https://github.com/iron-water/Chrix/blob/main/native/g3/smp-kernel.py) · [Hint handling](https://github.com/iron-water/Chrix/blob/main/tools/aot/aot_exec_hints.h) |
| **W3 · Persistent translation cache** | Broker-side work collects misses and can build or persist reusable translations. Reuse is tied to the runtime build and vCPU shape, and executable pages are checked against their contents. Cache misses use the checked execution paths. [Broker cache](https://github.com/iron-water/Chrix/blob/main/native/g3/jitcache-broker.hpp) · [Cache format](https://github.com/iron-water/Chrix/blob/main/tools/aot/aot_jitcache.h) |
| **W4 · 64-bit physical addresses** | Raised the amd64 RAM ceiling from 1536 MiB to 8192 MiB using 64-bit physical offsets and lengths. Host commit and residency admission still apply. ARM64 keeps its 1536 MiB ceiling. [Memory access](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/native/g2/managed/Memory.cs#L20-L27) · [RAM admission](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Admission.cs#L24-L31) |
| **W5 · Live machine** | Added amd64 checkpoints and recovery in a fresh Worker. The Linux `KW_PARK` boundary and quiescent devices allow guest task state to survive checkpoint, fork and restore. See [Live Machine](https://github.com/iron-water/Chrix/wiki/Live-Machine). [Checkpoint store](https://github.com/iron-water/Chrix/blob/main/product/HotMachineStore.cs) |

Translation-rule development can use formal artifacts alongside differential tests and fixed oracle vectors. The runtime runs the selected translation logic without a solver process. [AOT sources](https://github.com/iron-water/Chrix/blob/main/tools/aot/chrix_aot.py)

## ARM64, Wasm and SDK boundaries

- **ARM64 on Windows x64** uses the maintained managed engine and separate ARM64 guest kernel and root assets. Begin with the cold-boot and cold-disk lifecycle for Ubuntu, Alpine or Debian. [ARM64 engine](https://github.com/iron-water/Chrix/blob/main/native/g2/arm64/Arm64Vm.cs) · [Software tests](https://github.com/iron-water/Chrix/blob/main/tests/software/README.md)
- **Wasm in a browser or portable Node** uses a separate Linux kernel build and ARM64 instruction interpreter. Browser state is scoped to the origin and browser profile via OPFS. The portable Node path uses its own local storage. Each has a restore workflow within that backend and compatible assets. [Browser SDK](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md) · [Portable Node SDK](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md)
- **Windows SDK clients** call the Windows CLI and broker. The Python and Node adapters provide program execution and file operations. [FuFuCode Integration](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration) uses the native live CLI for workspace operations. [Python SDK](https://github.com/iron-water/Chrix/blob/main/sdk/python/README.md) · [Windows Node SDK](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md)
