# 常见问题

[English](https://github.com/iron-water/Chrix/wiki/FAQ) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md)

## 运行 Chrix 需要 WSL、Hyper-V 或内核驱动吗？

不需要。Windows x64 原生运行包完全以用户态应用运行，不依赖 WSL、Hyper-V、WHP 或 ring-0 内核驱动。编译 Linux 内核与客体镜像可在 Linux/WSL 构建机上进行。禁用虚拟化的干净主机正式验收仍开放。

## 谁拥有机器状态？谁处理 Linux 系统调用？

`chrixd` 通过 [Machine API v1](https://github.com/iron-water/Chrix/blob/main/api/machine-v1/README.md) 独占拥有机器登记与生命周期状态。每个 Worker 进程内的适配 Linux 内核处理真实 Linux 系统调用；执行引擎负责运行用户态代码并将系统调用、缺页与中断交给内核。

## ARM64 现在支持热检查点、分叉和恢复吗？

支持。自 P1 与 P8（`7ee3e8d`）起，**amd64 与 ARM64** 均支持热检查点、分叉、恢复、可写 9P 共享、端口发布与授权重绑定。ARM64 已在本机通过 2 vCPU / 4096 MiB 实测（运行在 Windows x64 宿主上）。ARM64 不设性能对齐目标，暂不支持 Windows on Arm 宿主。

## 为什么会有 `chrix-engine` 和 `chrix` 两个 Docker 上下文？

两者对应不同状态所有者，互不共享状态、互不回退：`chrix-engine` 经 vsock `2:4045` 转发至客体真 `dockerd`；`chrix` 由宿主 `chrixd` 编排隔离的 `containerd`/EROFS/BuildKit/Compose DNS/Ryuk 容器，并支持预热模板秒开。两者都不会改写 Docker Desktop 默认的 `docker_engine` 管道。[Docker 与容器](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers-zh-CN)

## Chrix 可以跑 Linux 图形应用和声音吗？

amd64 在显式授权租约下可以。Wayland 与 XWayland 应用（`foot`、GTK3、Firefox 本地页、`xterm`）走 vsock `2:4044`（当前为受检分片像素复制 + 可选 UTF-8 剪贴板）。独立 `Chrix.Desktop` 中还支持经 vsock `2:4046` 将 PulseAudio/PipeWire-Pulse 桥接到 Windows WASAPI，并在 `2:4047` 提供显式授权的有限 VirGL。ARM64 客体 GUI 尚未测试。[桌面与 Linux 应用](https://github.com/iron-water/Chrix/wiki/Desktop-and-Linux-Apps-zh-CN)

## 原来的 `integrations/FuFuCode/` 去哪了？

已在 `7ee3e8d` 移除，替换为位于 FuFuCode 宿主仓 `ext/chrix/` 的通用 [`provider-v1`](https://github.com/iron-water/Chrix/blob/main/api/provider-v1/README.md) 扩展：经 `Chrix.Sdk` 对接 `chrixd`，注册 21 个默认 `Free` 的锁键，并以 NTFS ProjFS/CloudFiles 投影工作区。[FuFuCode 接入](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration-zh-CN)

## 内核事件采集或整机回放默认开启吗？

都不默认开启。内核事件（`events-v1`）需显式启用且在入队前剥离路径、命令行、IP 与密钥。整机确定性回放（`replay.*`）是独立的单核离线后端（并非事件日志）。关于 `rc14p` 首次回放 RAM 差异的开放排查项，请见[观测与回放](https://github.com/iron-water/Chrix/wiki/Telemetry-and-Replay-zh-CN)。

## 如何避免把 API 密钥放进客体？

使用 `chrix secret set NAME`（DPAPI `SecretVault`）配合 `--egress-policy`（`SecretEgressProxy`），真实密钥只驻留 Broker 内存并在命中的 HTTPS 请求上动态注入。[CLI、SDK 与 MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK-zh-CN#盲凭据注入代理)

## 只克隆 Git 仓库能直接运行吗？

配合 .NET 11 SDK 与 Python，可在克隆目录直接编译 CLI、Worker、`.NET` SDK 与 `Chrix.Desktop` 并运行 `tools/product-contracts.py`。要真正启动 Linux，还需配套编译好的 PE 内核 DLL 与客体镜像资产。[构建与测试](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN)

## Chrix 使用什么许可证？

根目录 [`LICENSE`](https://github.com/iron-water/Chrix/blob/main/LICENSE) 为自定义 `APACHE2.0NC-1.0`（第 10 条载有 Anthropic 排除条款）。组装运行包或使用客体镜像时，请核对逐文件 SPDX 标识、适用的 [`COPYING`](https://github.com/iron-water/Chrix/blob/main/COPYING) 及第三方声明。
