# 构建与测试

[English](https://github.com/iron-water/Chrix/wiki/Build-and-Test) · [中文首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库主页](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 性能数据](https://github.com/iron-water/Chrix/wiki/Performance-zh-CN)

本页命令默认在 Chrix 源码根目录执行，参考版本为 `568690b`。可用 `git rev-parse --short=7 HEAD` 记录实际构建的提交。

## 编译 CLI 和 Worker

| 工具或输入 | 用途 |
| --- | --- |
| .NET SDK `11.0.100` | `global.json` 指定的构建基线。CLI 与 Worker 面向 `net11.0` 和 x64。[SDK 配置](https://github.com/iron-water/Chrix/blob/main/global.json) |
| MSVC x64、Windows SDK 和 PowerShell | 编译 Windows 原生启动器、设备 shim 和支持 DLL。原生工程使用 C17 与 C++20。[原生构建脚本](https://github.com/iron-water/Chrix/blob/main/native/g3/build.ps1) |
| Python | 运行构建、镜像和测试脚本。离线自包含打包要求 Python 3.11 或更新版本。[离线包输入](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md) |
| Go `1.27.0` | 编译可选的网络辅助程序。离线构建需要预先准备匹配的 Go 模块缓存。[模块定义](https://github.com/iron-water/Chrix/blob/main/native/g3/net/go.mod) |
| 内核及镜像输入 | 启动 amd64 客体需要相匹配的内核 DLL、initramfs、根文件系统和空白 ext4 覆盖盘。 |

无需客体镜像即可编译两个托管工程并检查 CLI 帮助。[CLI 工程](https://github.com/iron-water/Chrix/blob/main/product/Chrix.csproj) · [Worker 工程](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/Chrix.Worker.csproj)

```powershell
dotnet build product/Chrix.csproj -c Release
dotnet build native/g3/managed/Chrix.Worker.csproj -c Release
dotnet run --project product/Chrix.csproj -c Release --no-build -- --help
```

<a name="assemble-a-bootable-development-runtime"></a>

## 组装可启动的开发运行包

1. 在构建机准备固定的 Linux 源码、私有构建目录及 Kbuild／LLVM 工具。已有 Linux 构建机或 WSL 环境均可用于准备输入。在该环境执行 `CHRIX_ISA=amd64 bash tools/chrix-kernel.sh /path/to/kernel-output`，会生成 amd64 客体 PE 内核、`kernel.config` 和 `build-inputs.txt`。Windows 运行包使用构建产物独立启动。[内核构建入口](https://github.com/iron-water/Chrix/blob/main/tools/chrix-kernel.sh)
2. 准备 amd64 镜像与 `manifest.json`。Ubuntu 构建脚本使用已验证的匹配 Ubuntu 云镜像及 Linux 构建工具，生成清单并记录 initramfs、根镜像和空白覆盖盘的摘要。Alpine 使用独立的资产构建入口。[Ubuntu 资产](https://github.com/iron-water/Chrix/blob/main/tools/chrix-ubuntu-amd64.py) · [Alpine 资产](https://github.com/iron-water/Chrix/blob/main/tools/chrix-amd64-alpine.py)
3. 在 Windows x64 工具链环境组装到新目录。把示例中的内核和清单改为已准备的文件。脚本生成启动器和原生组件，将 amd64 内核放到 `x64/`，镜像放到 `assets/amd64/`。`-RequireComplete` 将必需部件缺失报告为构建失败。默认 DynJIT 构建需要 Windows 版 `clang.exe` 和 `lld-link.exe`，可通过 `-WindowsToolchain` 指定目录。已有兼容翻译 DLL 时可用 `-AotDll` 指定，准备好 Go 输入后可用 `-WithNetwork` 额外编译网络辅助程序。[运行时组装](https://github.com/iron-water/Chrix/blob/main/tools/chrix-build.ps1)

```powershell
$kernelDll = 'C:\chrix-inputs\x64\chrix-kernel.dll'
$amd64Manifest = 'C:\chrix-inputs\amd64\manifest.json'
.\tools\chrix-build.ps1 -Out '.work/runtime-amd64' `
  -Kernel $kernelDll -Assets $amd64Manifest -RequireComplete
```

开发运行目录需要 Windows x64 .NET 11 运行时。请保留翻译 DLL 配套的 `chrix-aot.json`。

离线自包含开发包还可由 `tools/chrix-bundle.ps1` 从预备输入树组装。默认使用 `.NET 11.0.0` 的 win-x64 发布包，另需本地 NuGet 与 Go 缓存、逐内核构建记录及第三方声明。按公开输入契约提供只读输入目录，并用 `python tools/chrix-bundle.py verify <包目录>` 校验清单和产物身份。组装完成后可按[快速开始](https://github.com/iron-water/Chrix/wiki/Getting-Started-zh-CN)进行离线启动。[离线包输入契约](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md) · [打包脚本](https://github.com/iron-water/Chrix/blob/main/tools/chrix-bundle.ps1)

## 选择定向验证

本机工程检出含 `docs/` 与基线锁文件，可用 `python -B -u tools/verify.py fast --build` 扫描托管与原生边界，并编译主线两个 Release 工程。`python -B -u tools/verify.py docs` 和 `pwsh docs/check-docs.ps1` 检查本地工程文档。仅有公开源码的克隆使用上节的直接构建命令和下列入库测试入口。[验证脚本的基线依赖](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/tools/verify.py#L16-L49) · [快速检查](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/tools/verify.py#L129-L163)

amd64 执行核心与高地址 ABI 测试需要把 `CHRIX_TEST_DYNJIT` 指到相匹配的 DynJIT DLL，并将其构建附属文件放在旁边。变量缺失时，依赖 DLL 的用例可能显示跳过。RAM 脚本的单元测试可单独运行，无需启动客体。[原生核心测试](https://github.com/iron-water/Chrix/blob/main/tests/aot/test_native_core.py) · [ABI2 高地址回归](https://github.com/iron-water/Chrix/blob/main/tests/aot/test_high_ram_abi2.py) · [RAM 测试入口](https://github.com/iron-water/Chrix/blob/main/tests/software/test_native_ram.py)

```powershell
$env:CHRIX_TEST_DYNJIT = (Resolve-Path '.work/runtime-amd64/x64/chrix-aot.dll').Path
python -B -m unittest tests.aot.test_native_core tests.aot.test_high_ram_abi2 -v
python -B -u tests/software/test_native_ram.py
```

Live 黑盒测试需要完整的 amd64 运行包与 Ubuntu 资产。`busy_fork.py` 另外要求客体有 Python 3，使用客体回环网络验证 TCP 行为。两个黑盒脚本各用独立的 `CHRIX_HOME` 并清理自建环境。快照编码测试仅运行编解码与坏输入检查，无需启动 Linux。[Live 生命周期测试](https://github.com/iron-water/Chrix/blob/main/tests/live/live_machine_test.py) · [忙态分叉测试](https://github.com/iron-water/Chrix/blob/main/tests/live/busy_fork.py) · [快照编码测试](https://github.com/iron-water/Chrix/blob/main/tests/live/codec/README.md)

```powershell
$cli = (Resolve-Path '.work/runtime-amd64/chrix.exe').Path
python -B -u tests/live/live_machine_test.py --cli $cli
python -B -u tests/live/busy_fork.py --cli $cli --out .work/wiki-busy-fork.json
dotnet run --project tests/live/codec/HotSnapshotCodec.Tests.csproj -c Release
```

还有原生 SMP 启动、SMP 与 DMA 静止点、8 vCPU 大内存编译、冻结 `npm install` 和 Agent 日常命令测试。按各自 README 或 `--help` 提供需要的运行包、内核、镜像和输入夹具。[原生 SMP](https://github.com/iron-water/Chrix/blob/main/tests/smp/native_smp_test.py) · [SMP 静止点](https://github.com/iron-water/Chrix/blob/main/tests/smp-quiesce/run.py) · [大内存编译](https://github.com/iron-water/Chrix/blob/main/tests/software/cc1-memory.py) · [npm 夹具](https://github.com/iron-water/Chrix/blob/main/tests/npm-install/README.md) · [Agent 考卷](https://github.com/iron-water/Chrix/blob/main/tests/agent-ops/README.md)

<a name="local-validation-record"></a>

## 本机验证记录

2026 年 12 月 20 日的开发记录包含 CLI 和 Worker Release 构建、原生核心与 AOT 回归、148 项 live 编解码用例、49 项 SMP 与静止点检查、两项真实 live 黑盒及 FuFuCode 适配器检查。4 GiB 和 8 GiB 客体分别以 8 vCPU 通过编译工作负载。8 GiB 轮次写入 5,120 MiB，正常退出。FuFuCode 各组范围见[集成验证](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration-zh-CN#build-and-verify-the-adapters)。[Live 黑盒](https://github.com/iron-water/Chrix/blob/main/tests/live/live_machine_test.py) · [大内存验收](https://github.com/iron-water/Chrix/blob/main/tests/software/cc1-memory.py)

对比构建时记录运行包和镜像摘要、客体架构、vCPU、RAM、工作负载、缓存状态、宿主及退出状态。冷启、热缓存执行和 live 恢复各自计量。记录中的 1536 MiB `npm install` 中位比 `0.9527` 来自本机候选包与对照包在该输入上的配对，完整矩阵的 G5 性能签署依然开放。[配对比较入口](https://github.com/iron-water/Chrix/blob/main/tests/perf-matrix/w3_offline_compare.py) · [剩余门禁](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN#open-gates)

各对安装耗时、私有提交量和工作集的区别见[性能数据](https://github.com/iron-water/Chrix/wiki/Performance-zh-CN)。
