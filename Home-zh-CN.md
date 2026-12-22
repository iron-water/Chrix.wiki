# Chrix

[English](https://github.com/iron-water/Chrix/wiki/Home) · [下一页 · 快速开始](https://github.com/iron-water/Chrix/wiki/Getting-Started-zh-CN)

Chrix 在 Windows 用户态中运行适配后的 Linux 内核、命令行程序、容器和图形应用，无需开启硬件虚拟化。每台原生环境将 Linux 内核与客体 CPU 引擎运行在零能力的 Windows x64 AppContainer Worker 中；每用户常驻服务 `chrixd` 通过 [Machine API v1](https://github.com/iron-water/Chrix/blob/main/api/machine-v1/README.md) 统一拥有机器登记与状态。原生后端不需要 WSL、Hyper-V、Windows Hypervisor Platform (WHP) 或 ring-0 内核驱动。[仓库 README](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md)

本 Wiki 对应基线提交 [`7ee3e8d`](https://github.com/iron-water/Chrix/commit/7ee3e8d434ef9e6a85d0c55ae6114a29608833ba)（`feat: deliver Chrix product layer P0-P8 (rc14/rc14p)`，2026-12-23 UTC+8），使用范围限定为**本机可信开发负载**。仓库提供源码、契约与测试夹具；启动 Linux 还需配套运行包与客体镜像资产。[构建输入说明](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md)

## 从这里开始

- **已有运行包？** 直接看[快速开始](https://github.com/iron-water/Chrix/wiki/Getting-Started-zh-CN)（或用 `tools/chrix-terminal.ps1` 接入 Windows Terminal）。
- **只有源码？** 先看[构建与测试](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN)。
- **已经在跑客体？** 通过 [CLI、SDK 与 MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK-zh-CN) 嵌入调用，在[活机器](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN)中分叉内存态，在 [Docker 与容器](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers-zh-CN)中运行容器，或在[桌面与 Linux 应用](https://github.com/iron-water/Chrix/wiki/Desktop-and-Linux-Apps-zh-CN)中启动 GUI 与音频。

## 文档导航

| 页面 | 内容 |
| --- | --- |
| [快速开始](https://github.com/iron-water/Chrix/wiki/Getting-Started-zh-CN) | 首次离线 amd64 启动、`chrixd`、Windows Terminal 启动器、`--init systemd` 与 live 模式入门。 |
| [CLI、SDK 与 MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK-zh-CN) | Machine API v1（`openrpc.json`）、.NET 11 / Python / Node.js / 浏览器 SDK、MCP、盲凭据代理、算力桥与胶囊。 |
| [活机器](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN) | amd64 / ARM64 热检查点、分叉与恢复、9P 共享、端口发布、授权重绑、取消与冷盘 CoW 分支。 |
| [Docker 与容器](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers-zh-CN) | 双独立端点：`chrix-engine`（客体 `dockerd`，vsock `2:4045`）与 `chrix`（隔离 containerd/BuildKit/Compose/模板）。 |
| [桌面与 Linux 应用](https://github.com/iron-water/Chrix/wiki/Desktop-and-Linux-Apps-zh-CN) | Avalonia `Chrix.Ui` 与 `Chrix.Desktop`、Wayland/XWayland（`2:4044`）、WASAPI 声音（`2:4046`）与显式授权 VirGL（`2:4047`）。 |
| [观测与回放](https://github.com/iron-water/Chrix/wiki/Telemetry-and-Replay-zh-CN) | 内核事件流（`events-v1`）、cgroup v2 `EXE1`/`EXA1`/`EXA2` 任务计量与预算、单核离线确定性整机回放。 |
| [FuFuCode 接入](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration-zh-CN) | FuFuCode `ext/chrix/` 的 `provider-v1` 扩展、21 个锁键、工作区投影，以及终端 Magpie/FUI 自动同步。 |
| [架构详解](https://github.com/iron-water/Chrix/wiki/Architecture-zh-CN) | 单一控制面、Broker/Worker 隔离、W0–W5 执行核心、内核加固、vsock 端口映射与 P0–P8 全景。 |
| [构建与测试](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN) | 工具链、组装打包、契约校验、live/Docker/UI/回放测试以及 `rc14`/`rc14p` 本机验收记录。 |
| [性能数据](https://github.com/iron-water/Chrix/wiki/Performance-zh-CN) | `rc14` npm 相对 WSL2、`agent-ops`、Postgres 模板冷启对比、ARM64 矩阵、`568690b` 分叉与 M0→M2 计数器。 |
| [安全与限制](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN) | 进程隔离、SecretVault/Egress、内核闸门、开放项、未收口关口与 `APACHE2.0NC-1.0` 许可证。 |
| [常见问题](https://github.com/iron-water/Chrix/wiki/FAQ-zh-CN) | 关于虚拟化、架构、Docker 上下文、图形音频、FuFuCode、回放与许可的常见疑问。 |

## 运行路径

| 路径 | `7ee3e8d` 覆盖范围 |
| --- | --- |
| **Windows x64 + amd64 客体** | 主线开发路径：Ubuntu 26.04.1（glibc 2.43）、Alpine（musl）、Node/npm、可选 `--init systemd`、SMP（1–8 vCPU）、最高 8192 MiB 内存、热恢复、双 Docker 模式、Wayland/XWayland、WASAPI 声音、显式授权 VirGL、内核事件、cgroup v2 任务预算与单核离线回放。 |
| **Windows x64 + ARM64 客体** | 功能对齐线：Ubuntu、Alpine、Debian、客体容器、双 Docker 端点、FuFuCode `provider-v1` 与热检查点/分叉/恢复（已实测 2 vCPU / 4096 MiB）。不设性能对齐目标；客体 GUI 未测；暂不支持 Windows on Arm 宿主。 |
| **浏览器与便携 Node（Wasm）** | 独立软件后端，内置 ARM64 Wasm 解释器与 OPFS/本地存储，支持 `initialize({major:1})` 子集握手，快照格式与 Windows Worker 不互通。 |

## 发布状态

`rc14`/`rc14p` 已在本机完成契约、守护服务、双架构热恢复、双 Docker 模式、FuFuCode `provider-v1`、桌面/Wayland/XWayland/声音/VirGL 及观测与预算验证。**完整签收仍开放：** 与运行中 Docker Desktop 的实机共存待验（本机无 Desktop context），`rc14p` 首次整机回放出现一次终态 RAM 差异（后续 4 份新录制 20 次回放全过，根因待查），G5 正式性能验收、禁用虚拟化的干净主机验收、独立安全审查及再分发审查仍未收口。[安全与限制](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN#开放关口)
