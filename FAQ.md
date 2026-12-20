# FAQ

[简体中文](https://github.com/iron-water/Chrix/wiki/FAQ-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md)

## Does running Chrix require WSL, Hyper-V or a driver?

The Windows x64 native runtime is a user-space application and runs without WSL, Hyper-V, WHP or a ring-0 driver. Kernel and image preparation can use an existing Linux or WSL build environment. Formal acceptance on a clean Windows system without virtualization support is still open. [Getting Started](https://github.com/iron-water/Chrix/wiki/Getting-Started) · [Open gates](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations#open-gates)

## Who handles Linux system calls?

The adapted Linux kernel inside the Worker implements Linux syscall semantics. The guest execution engine runs Linux programs and hands syscalls, faults and interrupts to the kernel. The broker handles host-side resources and policy. [Architecture](https://github.com/iron-water/Chrix/wiki/Architecture#the-windows-native-path)

## Can I run it directly from a Git clone?

A clone gives you the source, tests and build scripts. You can build the managed CLI and view `--help` with the pinned .NET SDK. Booting Linux also requires the matching native runtime, kernel and image assets. [Build and Test](https://github.com/iron-water/Chrix/wiki/Build-and-Test#assemble-a-bootable-development-runtime)

## What do amd64 and ARM64 refer to?

In CLI architecture flags they name the guest Linux ABI. Windows x64 is the host for both native guest paths in this baseline. `--arch amd64` selects the main development path. The ARM64 guest uses separate kernel and distribution assets and the maintained ARM64 engine. A native Windows ARM64 host build is outside this baseline. [Architecture](https://github.com/iron-water/Chrix/wiki/Architecture#arm64-wasm-and-sdk-boundaries) · [Worker project target](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/native/g3/managed/Chrix.Worker.csproj#L3-L10)

## Which Linux workloads have been exercised?

The amd64 path has run Ubuntu 26.04.1 with glibc 2.43, pinned Alpine tools, native Linux Node/npm and compiler workloads. The development package boots with Chrix init by default. An explicit `--init systemd` boot has been exercised with compatible Ubuntu assets. ARM64 tests cover Ubuntu, Alpine and Debian with matching assets. Treat support as specific to the tested kernel, guest image, ABI and workload. [Software test matrix](https://github.com/iron-water/Chrix/blob/main/tests/software/README.md) · [AMD64 workload tests](https://github.com/iron-water/Chrix/blob/main/tests/software/native-ubuntu.py)

## What is the difference between a cold snapshot and a live checkpoint?

A cold snapshot stores writable disk state for a later boot. A live checkpoint on Windows amd64 also records memory and Linux process state and can start a child in a fresh Worker. The source resumes after capture. Host resources are rebuilt, and established guest TCP streams reset in the child. Use cold disk tools for ARM64. [Live Machine](https://github.com/iron-water/Chrix/wiki/Live-Machine#cold-disk-workflow-and-local-evidence)

## Can I move a checkpoint to a different account, host or backend?

Use live checkpoints within the compatible native amd64 build and source environment under the same Windows account. Native live metadata is user-bound, and the restore checks boot artifacts and machine shape. Wasm snapshots have their own identity and storage rules. Transfer ordinary files when moving data between backends. [Checkpoint data](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations#checkpoint-data) · [Portable SDK](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md)

## Is browser mode the same as the Windows Node SDK?

The Windows Node SDK is a client for the Windows runtime. The browser SDK and the portable Node `PortableMachine` boot a local Wasm backend with its own ARM64 guest interpreter. The browser stores data in its origin-private file system, scoped to the browser profile and origin. [Browser SDK](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md) · [Node execution paths](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md)

## Will FuFuCode run every command in Chrix after I enable it?

Guest `run_command` routing requires the opt-in flag and a session in a registered Chrix-managed view. Other sessions use the existing FuFuCode route. In a Chrix view, command text uses a Linux shell and the cwd must map into the guest. [FuFuCode Integration](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration#workspace-and-command-behavior)

## Can I deploy this for untrusted workloads or redistribute a binary bundle?

The supported scope is trusted local development. The performance, clean-host, independent security and distribution gates still need the work listed in [Security and Limitations](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations#open-gates). Check the applicable source and component terms when assembling a development runtime. [Repository license section](https://github.com/iron-water/Chrix/blob/main/README.md#license)
