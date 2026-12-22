# 桌面与 Linux 应用

[English](https://github.com/iron-water/Chrix/wiki/Desktop-and-Linux-Apps) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 观测与回放](https://github.com/iron-water/Chrix/wiki/Telemetry-and-Replay-zh-CN)

P5 与 P6 新增了 Windows 桌面管理应用（`Chrix.Desktop`）、可复用的 Avalonia 12.1.3 组件库（`Chrix.Ui`），以及宿主侧 Wayland/XWayland 显示、双向剪贴板、WASAPI 声音桥与显式授权的有限 VirGL。

## `Chrix.Ui` 与 `Chrix.Desktop`（P5）

独立托盘应用 [`ui/Chrix.Desktop`](https://github.com/iron-water/Chrix/blob/main/ui/Chrix.Desktop/) 与 FuFuCode 工作区扩展页复用同一个 `ChrixManagementView`（[`ui/Chrix.Ui`](https://github.com/iron-water/Chrix/blob/main/ui/Chrix.Ui/README.md)）。界面不落盘独立机器表、凭据、终端记录或事件日志，全部状态均来自 `chrixd` 与 `Chrix.Sdk`。

| 页面 | 功能 |
| --- | --- |
| Machines | 作用域机器列表、创建向导、启停与确认删除。 |
| Images | 按客体架构（`amd64` / `arm64`）分组的镜像目录。 |
| Terminal | 基于配对原始字节流的客体 `pty.open`（有界纯文本 VT 视图，非完整 xterm 模拟）。 |
| Snapshots & branches | 具名检查点、显式冷/热分叉、恢复、删除与分支树切换。 |
| Statistics | 实时整机/任务计量指标及执行/预算结果。 |
| Docker engine / isolated | 两个独立 Docker 模式的只读清单视图（不修改 Docker context）。 |
| Settings | 停机配置、能力清单、授权摘要与可选内核采集开关（FuFuCode 内额外展示宿主锁状态）。 |
| Linux apps | 显示状态与偏好、授权 P6 呈现槽与仅限独立桌面端的声音开关。 |

常用启动参数：

- `--chrix-exe C:\abs\path\chrix.exe` — 显式指定 CLI 路径（不搜 `PATH`、不提权、不改开机自启）。
- `--idle-seconds N`（默认 `120`）或 `--tray --resident` — 二选一，仅在由桌面端拉起缺失 `chrixd` 时生效。
- `--pipe NAME` / `--no-autostart` — 连接指定本地管道且不自动启动服务。

## Wayland 与 XWayland 显示（`vsock 2:4044`，P6）

[`api/wayland-v1`](https://github.com/iron-water/Chrix/blob/main/api/wayland-v1/README.md) 定义在单条私有 virtio-vsock 流（`2:4044`，不占 IP 或 Windows 端口）上复用的 `CWLD` v1 二进制协议：

- 客体应用连接 `XDG_RUNTIME_DIR` 下 `0600` Unix 套接字，由客体中继将 Wayland 消息与 `SCM_RIGHTS` FD 边带记录（`shmPool`、`keymap`、`clipboardSink`、`clipboardSource`）转发至宿主合成器（`ui/Chrix.Wayland`）。
- **默认无授权**：必须持有绑定 `(instanceId, runId, leaseGeneration)` 的 Broker 显示租约；撤权立即清除焦点与输入并断开流。
- **剪贴板**：仅限显式授权的 UTF-8 纯文本（禁止文件/路径及失焦后台轮询）。
- **恢复与分叉**：热恢复/分叉后 vsock 流重置，子机默认不开显示、不接管父窗口；应用在新租约/epoch 下重连（不支持重连的 X11 `xterm` 由客体监督器重启）。
- **`rc14` 本机实测（amd64）**：`foot`、GTK3、Firefox 本地页、XWayland `xterm`、键鼠、双向剪贴板、恢复与派生均通过；`xterm` 检查点采集耗时 `16,587 ms`，子机重新拉起 X11 窗口。

**像素传输边界**：当前实现采用受检分片 `readPixels`/`pixelData` 复制（`softwareShm`），尚未实现提案中的零拷贝页导出；合成器绝不映射整段客体 RAM。

## WASAPI 声音桥（`vsock 2:4046`）

[`api/audio-v1`](https://github.com/iron-water/Chrix/blob/main/api/audio-v1/README.md) 定义独立的 `AUD1` v1 PCM 协议（交错 `s16le`，8000–96000 Hz，1–2 声道），经 virtio-vsock `2:4046` 将客体 PulseAudio / PipeWire-Pulse 桥接到 Windows 用户态 WASAPI（`ui/Chrix.Audio`）。

- 仅在独立 `Chrix.Desktop` 中提供（`ChrixUiHostOptions.Workspace` 恒传 `null`，禁止扩展接触私有音频通道）。
- 播放需显式开启；麦克风采集为二次显式开关，关闭播放时自动复位。
- 宿主无可用音频端点时，`hello` 明确返回 `unavailable (10)`，不伪装播放成功。
- **`rc14` 本机实测**：PulseAudio 与 PipeWire-Pulse 的 WASAPI 路径各排空 `9,600` 帧静音数据。

## 有限显式授权 VirGL（`vsock 2:4047`）

在 virtio-vsock `2:4047` 接入了显式授权的有限 VirGL 路径（[`product/VirglRuntime.cs`](https://github.com/iron-water/Chrix/blob/main/product/VirglRuntime.cs)）。`rc14` 实测 `Mesa 26.0.8` 16×16 读回 `0` 错误，仅代表受限验证路径，不代表通用 GPU 虚拟化。

## 当前限制

- 像素路径为受检分片复制（尚未实现零拷贝导出）。
- ARM64 客体 GUI 尚未测试。
- Avalonia Headless 测试（9 页）与真服务自动化检查（33 项）及独立窗口/托盘实测均已通过，但不把 Headless 结果等同为人工点击验收。
- 真实麦克风听感、默认设备热切换与 PipeWire 原生 `pw-cat` 尚未验收。
