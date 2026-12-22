# 构建与测试

[English](https://github.com/iron-water/Chrix/wiki/Build-and-Test) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 性能数据](https://github.com/iron-water/Chrix/wiki/Performance-zh-CN)

以下命令在 Windows x64 的 Chrix 源码根目录执行。参考基线：[`7ee3e8d`](https://github.com/iron-water/Chrix/commit/7ee3e8d434ef9e6a85d0c55ae6114a29608833ba)。

## 工具链与输入

| 工具 / 输入 | 作用 |
| --- | --- |
| **.NET SDK `11.0.100`** | 固定在 [`global.json`](https://github.com/iron-water/Chrix/blob/main/global.json)，目标 `net11.0` x64。 |
| **MSVC x64 与 Windows SDK** | 编译原生启动器、Worker shim 与支撑 DLL（C17 / C++20）。 |
| **Go `1.27.0`** | 构建可选网络辅助程序（`native/g3/net/go.mod`）；离线需本地 Go 模块缓存。 |
| **Python 3.11+** | 契约校验、资产构建与自动化测试脚本。 |
| **Avalonia `12.1.3`** | `Chrix.Ui` 与 `Chrix.Desktop` 依赖（离线构建需本地 NuGet 缓存）。 |
| **内核与客体资产** | 启动 Linux 需匹配的 PE 客体内核 DLL、initramfs、根镜像与空白 ext4 overlay。 |

## 无客体资产时的构建与契约校验

```powershell
dotnet build product/Chrix.csproj -c Release
dotnet build native/g3/managed/Chrix.Worker.csproj -c Release
dotnet build sdk/dotnet/Chrix.Sdk.csproj -c Release
dotnet build ui/Chrix.Desktop/Chrix.Desktop.csproj -c Release
dotnet run --project tests/live/codec/HotSnapshotCodec.Tests.csproj -c Release
python -B tools/product-contracts.py
```

`tools/product-contracts.py` 校验 `api/` 下全部冻结契约并执行零依赖假服务端套件（76 个 OpenRPC 方法、216 个 schema、1 类通知、21 个 provider 锁定义、49 条隔离 Docker 路由、73 条 live 向量、90 条事件向量与假服务端 `100/100`）。

## 组装可启动运行包

1. 在含固定 Linux 源码树与 Kbuild/LLVM 的 Linux/WSL 构建环境中，通过 [`tools/chrix-kernel.sh`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-kernel.sh) 指定 `CHRIX_ISA=amd64`（或 `arm64`）编译 PE 客体内核 DLL。
2. 通过 [`tools/chrix-ubuntu-amd64.py`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-ubuntu-amd64.py)、[`tools/chrix-amd64-alpine.py`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-amd64-alpine.py) 或 [`tools/chrix-arm64-assets.py`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-arm64-assets.py) 准备客体资产与 `manifest.json`。
3. 使用 [`tools/chrix-build.ps1`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-build.ps1) 组装运行目录（ARM64 加 `-Arm64Kernel`，网络助手加 `-WithNetwork`，强校验加 `-RequireComplete`）：

```powershell
.\tools\chrix-build.ps1 -Out '.work/runtime-amd64' `
  -Kernel 'C:\chrix-inputs\x64\chrix-kernel.dll' `
  -Assets 'C:\chrix-inputs\amd64\manifest.json' -RequireComplete
```

离线自包含打包（含清单摘要与第三方声明）见 [`tools/chrix-bundle.ps1`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-bundle.ps1) 与 [`tests/public-build/inputs.md`](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md)。

## 专项回归入口

```powershell
# 静态红线扫描 + 主线 2 工程 Release 构建
python -B -u tools/verify.py fast --build

# Machine API v1 与 SDK 契约测试（默认假端；--pipe default 直连真 chrixd）
python -B -u tests/machine-v1/contract_test.py
python -B -u tests/sdk/python_machine.py
node tests/sdk/machine.mjs

# 双架构热恢复（amd64 与 ARM64 4 GiB）
python -B -u tests/live/live_machine_test.py --cli "$b/chrix.exe" --arch amd64
python -B -u tests/live/live_machine_test.py --cli "$b/chrix.exe" --arch arm64 --cpus 2 --ram 4096
python -B -u tests/live/busy_fork.py --cli "$b/chrix.exe" --cpus 4 --ram 512 --out .work/busy-4c-512.json

# FuFuCode provider-v1 端到端与 Windows Terminal ConPTY 套件
python -B -u tests/provider-v1/e2e/run.py --bundle $b --arch amd64
python -B -u tests/linux-apps/f04_fui_launch_test.py --runtime $b --assets "$b/assets/amd64/manifest.json"

# 单 vCPU 整机确定性回放（含篡改负测）
python -B -u tests/replay/real.py --bundle $b --assets "$b/assets/amd64/manifest.json" --out .work/replay-out --playbacks 5
```

## `rc14` / `rc14p` 本机验收记录

- **G1 契约**：六组 14 份规范化 JSON 与冻结清单一致；假服务端 `100/100`（0 失败、0 跳过）；精简与空能力握手均验证事件订阅被拒 `-32003`。
- **G2 · P0（`chrixd` 与 SDK）**：真端 **87** 项通过（主套件 85 + 30 秒流 TTL 与隔离 Docker 条件项 2）；Python / Node.js / .NET SDK、CLI、MCP、持久会话、Worker 回收与 Wasm 子集握手通过。
- **G3 · P1 / P8（热恢复）**：amd64 与 ARM64（2c / 4096 MiB）通过热检查点、分叉、恢复、取消、损坏拒绝、冷回滚、可写 9P 共享、根身份替换拒绝、端口重发布与授权重绑。
- **G4 · P2（FuFuCode）**：双架构在真实 `FumoHost` 中通过（分支、140 文件枚举、绑定/未绑定路由、CPU 锁拦截、卸载失败关闭、微内核 11 项、补充向量 9 项、连续 12 次取消）。
- **G5 · P3 与 G6 · P4（Docker）**：两端点通过原版 Testcontainers Postgres/Redis + Ryuk、Compose DNS 隔离、重启持久、引擎机热分叉、BuildKit 摘要一致性及 Postgres 模板秒开（`183.688 s` → `26.444 s` / `25.523 s`）。Docker Desktop 实机共存待验。
- **G7 · P5 / P6（桌面、图形、声音、VirGL）**：9 页 Avalonia Headless + 33 项真端检查、独立窗口/托盘、Wayland（`foot`、GTK3、Firefox 本地页、XWayland `xterm`）、PulseAudio/PipeWire WASAPI（9,600 帧排空）与显式授权有限 VirGL（`Mesa 26.0.8` 16×16 读回）。
- **G8 · P7（事件、预算与回放）**：真实 `curl` 产生 `kernel.exec` 与 `kernel.connect`；CPU/指令预算暂停恢复与三档停驻（`5.5 / 8 / 9.5 s` → `5,768 / 8,181 / 9,654 ms`）通过；新录制 4 份共 20 次回放全过，首次 `rc14p` 终态 RAM 差异根因仍开放。
