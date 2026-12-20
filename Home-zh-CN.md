# Chrix

[English](https://github.com/iron-water/Chrix/wiki/Home) · [仓库主页](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 快速开始](https://github.com/iron-water/Chrix/wiki/Getting-Started-zh-CN)

Chrix 在 Windows 用户态运行适配版 Linux 内核和 Linux 程序。每个原生环境的内核与客体执行引擎同处一个 Windows x64 Worker 进程。Linux 内核处理系统调用、文件系统和进程调度，Windows Broker 管理环境生命周期、设备和宿主资源授权。原生运行时以普通 Windows 应用运行，无需 Hyper-V、Windows Hypervisor Platform（WHP）、WSL 或内核驱动。[项目 README](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md)

本文档以 **`568690b`**（`feat: unify native execution core and live machine recovery`，2026 年 12 月 20 日 UTC）为基线。amd64 主线与 W0–W5 执行核心在本机完成了构建和功能回归。当前版本面向**本机可信开发负载**。仓库提供源码、构建脚本和测试夹具，实际启动客体需要另外准备配套的运行包和镜像资产。[构建输入清单](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md)

## 从哪里开始

**已有运行包**，先看[快速开始](https://github.com/iron-water/Chrix/wiki/Getting-Started-zh-CN)。**只有源码**，先看[构建与测试](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN)。**客体已运行**，可直接试用[应用程序调用](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK-zh-CN)或[带进程状态的热分叉](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN)。

| 页面 | 内容 |
| --- | --- |
| [快速开始](https://github.com/iron-water/Chrix/wiki/Getting-Started-zh-CN) | 使用已准备的运行包启动离线 amd64 Ubuntu，验证客体架构和 PID 1。 |
| [CLI、SDK 与 MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK-zh-CN) | 通过 PowerShell、Python、Node.js 或 MCP 执行命令并核对输出字节。 |
| [架构](https://github.com/iron-water/Chrix/wiki/Architecture-zh-CN) | 了解 Linux 系统调用如何进入内核、执行核心如何检查访存，以及 W0–W5 各自交付的能力。 |
| [活机器](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN) | 创建检查点、分叉和恢复客体进程状态，执行及取消结构化命令。 |
| [构建与测试](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN) | 编译 CLI 和 Worker、组装运行目录、选择定向测试。 |
| [安全与限制](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN) | 查看宿主授权、检查点处理边界和待完成的放行门禁。 |
| [FuFuCode 集成](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration-zh-CN) | 在兼容的 FuFuCode 工作树中接入可选的工作区和命令适配器。 |
| [性能数据](https://github.com/iron-water/Chrix/wiki/Performance-zh-CN) | 解读配对计时、子机就绪时延、工作集与私有提交量。 |
| [常见问题](https://github.com/iron-water/Chrix/wiki/FAQ-zh-CN) | 核对运行依赖、架构与快照兼容性、构建和发布状态。 |

## 运行路径

| 路径 | `568690b` 支持范围 |
| --- | --- |
| **Windows x64 宿主，amd64 客体** | 当前主线。已验证 Ubuntu 26.04.1 amd64、glibc 2.43 和固定版本 Alpine 用户态，并在配套 Ubuntu 镜像上通过 `--init systemd` 验证了 `systemd` PID 1。支持受检执行、1–8 个 vCPU 与最高 8 GiB 客体 RAM 配置，受宿主内存准入限制。实现了 live checkpoint、fork、restore。 |
| **Windows x64 宿主，ARM64 客体** | 次要维护路径。配套的 ARM64 托管引擎和资产已用于 Ubuntu、Alpine、Debian 工作负载。使用冷启动和冷盘快照，ARM64 live restore 仍待实现。 |
| **浏览器与便携 Node Wasm** | 独立的软件后端，使用 ARM64 客体解释器、自有设备与快照格式。浏览器持久化使用按来源隔离的私有文件系统（OPFS）。 |

实现和存储边界见[架构](https://github.com/iron-water/Chrix/wiki/Architecture-zh-CN)。[发行版测试说明](https://github.com/iron-water/Chrix/blob/main/tests/software/README.md) · [浏览器后端](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md)

## 放行状态

当前记录覆盖本机启动、指令翻译、SMP、大内存、活机器恢复与 FuFuCode 集成。完整场景矩阵的 G5 性能签署、关闭虚拟化的干净 Windows 机器验收、独立安全审查、依赖与许可再分发审查，以及 ARM64 live restore 均待完成。[安全与限制](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN#open-gates) · [本机验证记录](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN#local-validation-record)
