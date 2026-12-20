# 常见问题

[English](https://github.com/iron-water/Chrix/wiki/FAQ) · [中文首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库主页](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md)

## 运行 Chrix 需要 WSL、Hyper-V 或驱动吗？

Windows x64 原生运行时以用户态应用运行，无需 WSL、Hyper-V、WHP 或 ring-0 驱动。准备内核和镜像时可以使用已有 Linux 或 WSL 构建环境。无虚拟化的干净 Windows 机器仍待正式验收。[快速开始](https://github.com/iron-water/Chrix/wiki/Getting-Started-zh-CN) · [当前门禁](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN#open-gates)

## 谁处理 Linux 系统调用？

Worker 内的适配版 Linux 内核实现 Linux 系统调用语义。客体执行引擎执行 Linux 用户程序，在系统调用、缺页或中断时与内核交接。Broker 负责宿主资源与访问策略。[Windows 原生架构](https://github.com/iron-water/Chrix/wiki/Architecture-zh-CN#the-windows-native-path)

## 克隆仓库后可以直接启动客体吗？

源码克隆包含代码、测试和构建脚本。使用固定的 .NET SDK 可以先编译 CLI 并查看 `--help`。启动客体还需要匹配的原生 Worker、内核和镜像资产。[组装运行包](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN#assemble-a-bootable-development-runtime)

## `amd64` 和 `ARM64` 指的是宿主还是客体？

CLI 架构参数指定 Linux 客体 ABI。两条 Windows 原生客体路径在本基线都使用 x64 宿主构建。`--arch amd64` 选择主线，ARM64 客体使用独立内核、镜像和保留维护的托管执行引擎。Windows ARM64 原生宿主构建在本基线支持范围之外。[架构支持范围](https://github.com/iron-water/Chrix/wiki/Architecture-zh-CN#arm64-wasm-and-sdk-boundaries) · [Worker 目标平台](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/native/g3/managed/Chrix.Worker.csproj#L3-L10)

## 实际验证过哪些 Linux 工作负载？

amd64 路径已运行 Ubuntu 26.04.1、glibc 2.43、固定版本 Alpine 工具、Linux x64 Node/npm 和编译工作负载。默认启动 Chrix init，配套 Ubuntu 镜像的 `systemd` PID 1 已通过显式的 `start --init systemd` 验证。ARM64 路径有配套资产的 Ubuntu、Alpine 和 Debian 实测。兼容范围以测过的内核、镜像、ABI 和负载为准。[软件测试矩阵](https://github.com/iron-water/Chrix/blob/main/tests/software/README.md) · [amd64 工作负载](https://github.com/iron-water/Chrix/blob/main/tests/software/native-ubuntu.py)

## 冷盘快照和 live checkpoint 有何区别？

冷盘快照在停机后保存可写磁盘，下次启动重新建立进程。Windows amd64 的 live 检查点同时保存内存与 Linux 进程状态，在新的 Worker 中恢复子环境。源环境完成捕获后继续运行。子环境重建宿主资源，已建立的 TCP 流重置。ARM64 使用冷盘流程。[冷盘流程与验证](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN#cold-disk-workflow-and-local-evidence)

## 可以把 live 检查点转到另一个账户、机器或后端吗？

当前恢复范围为同一 Windows 用户下的原生 amd64 兼容运行包和同一源环境身份。Live 元数据与用户绑定，恢复时还会检查启动资产和机器拓扑。Wasm 快照有独立的身份和存储规则。跨后端可通过普通文件交换数据。[检查点数据](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN#checkpoint-data) · [便携 SDK](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md)

## 浏览器模式与 Windows Node SDK 各用哪条运行路径？

Windows Node SDK 客户端连接 Windows 原生运行时。浏览器 SDK 与便携 Node 的 `PortableMachine` 在本地启动独立的 Wasm 后端，使用 ARM64 客体解释器。浏览器以来源和浏览器配置文件为范围在 OPFS 中持久化数据。[浏览器 SDK](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md) · [Node 执行路径](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md)

## 开启 FuFuCode 集成后，哪些命令会进入客体？

当显式启用集成并且会话位于登记的 Chrix 托管视图时，`run_command` 才走客体。其他会话使用普通 FuFuCode 路径。在 Chrix 视图中，命令由 Linux shell 解释，工作目录必须映射到客体视图内。[工作区与命令行为](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration-zh-CN#workspace-and-command-behavior)

## 可以托管不可信负载或公开分发二进制包吗？

当前版本支持本机可信开发。完整的 G5 性能签署、干净宿主验收、独立安全审查及分发复核仍在待办。构建本地开发包时，以仓库文件与相关组件所带的许可和声明为准。[未完成门禁](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN#open-gates) · [项目许可与发布说明](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md)
