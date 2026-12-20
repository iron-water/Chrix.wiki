# Build and Test

[简体中文](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · Performance](https://github.com/iron-water/Chrix/wiki/Performance)

Run the commands on this page from the Chrix source root. The reference source for these examples is `568690b`. Use `git rev-parse --short=7 HEAD` to record the version you build.

## Build the CLI and Worker

| Tool or input | Role |
| --- | --- |
| .NET SDK `11.0.100` | The pinned baseline in `global.json`. The CLI and Worker target `net11.0` and x64. [SDK pin](https://github.com/iron-water/Chrix/blob/main/global.json) |
| MSVC x64, Windows SDK and PowerShell | Build the native launcher, Worker shim and support DLLs. The native source uses C17 and C++20. [Native build script](https://github.com/iron-water/Chrix/blob/main/native/g3/build.ps1) |
| Python | Run build, asset and test scripts. The offline bundle input contract requires Python 3.11 or newer. [Bundle inputs](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md) |
| Go `1.27.0` | Build the optional network helper. An offline build needs the matching Go module cache. [Module manifest](https://github.com/iron-water/Chrix/blob/main/native/g3/net/go.mod) |
| Prepared kernel and image inputs | An amd64 guest boot requires a matching kernel DLL, initramfs, root filesystem and blank ext4 overlay. Start with the kernel and image recipes below. |

Build the managed products and check that the CLI reports its command surface. These commands work before guest image preparation. [Product project](https://github.com/iron-water/Chrix/blob/main/product/Chrix.csproj) · [Worker project](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/Chrix.Worker.csproj)

```powershell
dotnet build product/Chrix.csproj -c Release
dotnet build native/g3/managed/Chrix.Worker.csproj -c Release
dotnet run --project product/Chrix.csproj -c Release --no-build -- --help
```

## Assemble a bootable development runtime

1. Prepare the pinned Linux source and the Kbuild/LLVM build environment. With those inputs in place, `CHRIX_ISA=amd64 bash tools/chrix-kernel.sh /path/to/kernel-output` produces the amd64 guest PE kernel, kernel config and build input record. An existing Linux builder or WSL environment is suitable for build work. The resulting Windows runtime starts independently of that build environment. [Kernel build entry](https://github.com/iron-water/Chrix/blob/main/tools/chrix-kernel.sh)
2. Prepare the amd64 asset set and its `manifest.json`. The Ubuntu builder takes a verified, matching Ubuntu cloud root and Linux build tools. Its manifest binds the initramfs, root image and blank overlay to their digests. The Alpine builder is a separate input path. The standard amd64 development package boots with Chrix init. A compatible Ubuntu asset set can boot systemd when you select `--init systemd`. [Ubuntu asset builder](https://github.com/iron-water/Chrix/blob/main/tools/chrix-ubuntu-amd64.py) · [Alpine asset builder](https://github.com/iron-water/Chrix/blob/main/tools/chrix-amd64-alpine.py)
3. Assemble into a new runtime directory from a Windows x64 toolchain shell. In the example below, replace the two input paths with your prepared kernel and amd64 manifest. The assembler builds the launcher and native components, places the guest kernel under `x64/`, and copies the matching image files under `assets/amd64/`. `-RequireComplete` makes missing required components an error. The default DynJIT build needs Windows `clang.exe` and `lld-link.exe`. Supply both via `-WindowsToolchain` or use `-AotDll` with a matching prebuilt translator. Add `-WithNetwork` only if you need the network helper and have its Go inputs. [Runtime assembler](https://github.com/iron-water/Chrix/blob/main/tools/chrix-build.ps1)

```powershell
$kernelDll = 'C:\chrix-inputs\x64\chrix-kernel.dll'
$amd64Manifest = 'C:\chrix-inputs\amd64\manifest.json'
.\tools\chrix-build.ps1 -Out '.work/runtime-amd64' `
  -Kernel $kernelDll -Assets $amd64Manifest -RequireComplete
```

The assembled development directory uses the Windows x64 .NET 11 runtime. Keep the matching `chrix-aot.json` with the translator DLL.

For self-contained offline development bundles, `tools/chrix-bundle.ps1` assembles from a prepared input tree and local NuGet and Go caches. Its input list includes the per-kernel provenance records and third-party notices. Use the verification command in that contract to check inventory and artifact identity. [Offline bundle input specification](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md) · [Bundle assembler](https://github.com/iron-water/Chrix/blob/main/tools/chrix-bundle.ps1)

## Choose focused checks

The engineering checkout provides `python -B -u tools/verify.py fast --build` for the static boundary scan and the two main Release builds. `python -B -u tools/verify.py docs` and `pwsh docs/check-docs.ps1` check engineering documentation. These guards use the local `docs/` tree and its baseline input file. In a source-only clone, use the direct build commands above and the tracked test entry points below. [Verification script](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/tools/verify.py#L129-L184)

For amd64 engine checks, set `CHRIX_TEST_DYNJIT` to the matching DLL with its build sidecar alongside it. Without this variable the DLL-backed tests can skip. The RAM harness unit tests can run without booting a guest. [Native-core tests](https://github.com/iron-water/Chrix/blob/main/tests/aot/test_native_core.py) · [High-address ABI regression](https://github.com/iron-water/Chrix/blob/main/tests/aot/test_high_ram_abi2.py) · [RAM harness tests](https://github.com/iron-water/Chrix/blob/main/tests/software/test_native_ram.py)

```powershell
$env:CHRIX_TEST_DYNJIT = (Resolve-Path '.work/runtime-amd64/x64/chrix-aot.dll').Path
python -B -m unittest tests.aot.test_native_core tests.aot.test_high_ram_abi2 -v
python -B -u tests/software/test_native_ram.py
```

The live black-box tests require a complete amd64 runtime with matching Ubuntu assets. The busy-fork case also needs guest Python 3. `$cli` points to the built `chrix.exe`. The tests create isolated homes and clean up their own guest environments. The codec test exercises the versioned state format without booting Linux. [Live lifecycle test](https://github.com/iron-water/Chrix/blob/main/tests/live/live_machine_test.py) · [Busy-fork test](https://github.com/iron-water/Chrix/blob/main/tests/live/busy_fork.py) · [Codec tests](https://github.com/iron-water/Chrix/blob/main/tests/live/codec/HotSnapshotCodec.Tests.csproj)

```powershell
$cli = (Resolve-Path '.work/runtime-amd64/chrix.exe').Path
python -B -u tests/live/live_machine_test.py --cli $cli
python -B -u tests/live/busy_fork.py --cli $cli --out .work/wiki-busy-fork.json
dotnet run --project tests/live/codec/HotSnapshotCodec.Tests.csproj -c Release
```

Other focused inputs include the real SMP boot test, the quiescence suite, frozen `npm install` and agent command cases, and the eight-vCPU high-memory compiler workload. Use each runner's `--help` or README to supply the kernel, assets and workload it expects. [Native SMP](https://github.com/iron-water/Chrix/blob/main/tests/smp/native_smp_test.py) · [SMP and DMA quiescence](https://github.com/iron-water/Chrix/blob/main/tests/smp-quiesce/run.py) · [Large-memory compiler workload](https://github.com/iron-water/Chrix/blob/main/tests/software/cc1-memory.py) · [npm fixture](https://github.com/iron-water/Chrix/blob/main/tests/npm-install/README.md) · [Agent operations](https://github.com/iron-water/Chrix/blob/main/tests/agent-ops/README.md)

## Local validation record

The December 20, 2026 development record reports successful Release builds of the CLI and Worker, AOT and native-core coverage, 148 live codec cases, 49 SMP and quiescence checks, both real live-machine black-box cases, and FuFuCode adapter checks. Separate eight-vCPU workloads booted with 4 GiB and 8 GiB of guest RAM. The recorded 8 GiB checks include a run that wrote 5,120 MiB into guest RAM and a successful compiler workload. [Live tests](https://github.com/iron-water/Chrix/blob/main/tests/live/live_machine_test.py) · [Memory workload and acceptance checks](https://github.com/iron-water/Chrix/blob/main/tests/software/cc1-memory.py)

When comparing builds, record the runtime and image digests, guest architecture, CPU count, RAM, workload, cache state, host and exit status. Test cold startup, warmed execution and live recovery under their own conditions. The recorded 1536 MiB `npm install` candidate/control median ratio of `0.9527` compares local builds on that input. Formal G5 performance sign-off across the complete matrix remains open. [Comparison tool](https://github.com/iron-water/Chrix/blob/main/tools/chrix-compare.py) · [Open gates](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations#open-gates)

See [Performance](https://github.com/iron-water/Chrix/wiki/Performance) for the individual timing pairs and the distinction between private commit and working set.
