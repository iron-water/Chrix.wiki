# 架构

[English](https://github.com/iron-water/Chrix/wiki/Architecture) · [中文首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库主页](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 构建与测试](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN)

<a name="the-windows-native-path"></a>

## Windows 原生路径

每个原生环境在一个 Windows x64 Worker 进程内运行适配版 Linux 内核与客体 CPU 引擎。Broker 和运行时守护进程可以位于独立的 Windows 进程。Linux 负责客体进程调度和系统调用，Linux `fork()` 创建的是客体内核管理的任务。内核经 Linux Kbuild 构建并封装为 Windows PE 映像。`amd64` 与 `arm64` 选择客体用户 ABI、引擎和配套内核，两条原生客体路径均使用 Windows x64 宿主构建。[内核构建](https://github.com/iron-water/Chrix/blob/main/native/g3/build-linux.sh) · [宿主检查与客体 ISA](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Broker.cs#L145-L176)

```text
Windows CLI、SDK 或 MCP 客户端
  └─ Broker             环境身份、租约、权限、存储、本地 IPC
       └─ 隔离 Worker   原生 shim、Linux 内核、设备、客体 CPU 引擎
            Linux 程序 → 受检指令执行 → Linux 系统调用、缺页或信号
```

- **Broker** 持有环境记录和可写盘句柄，依据活跃实例及授权处理宿主资源请求。客体使用只读根镜像与独立可写覆盖层。宿主目录、网络服务与可选能力由 Broker 执行访问策略。[Broker](https://github.com/iron-water/Chrix/blob/main/product/Broker.cs) · [具名环境](https://github.com/iron-water/Chrix/blob/main/product/Workspace.cs)
- **Worker** 的原生 shim 负责内核交接。SMP 使用真实的 Windows 线程和每 vCPU 独立执行状态。设备模型处理 virtio 块设备、控制台、网络和 vsock，并经检查的通道连接 Broker 提供的 9P 等资源。[原生 shim](https://github.com/iron-water/Chrix/blob/main/native/g3/shim-device.c) · [设备模型](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/Virtio.cs)
- **执行引擎** 解码 Linux 用户态指令。amd64 的快路径使用原生 AOT 及受检在线 DynJIT。C# 解释器、托管 IL 块、固定宿主算术叶函数 HostMath 和冻结的离线 AOT 保留作对照或回退。系统调用进入真 Linux 内核。引擎只分派经过验证的宿主代码，客体字节经解码并接受权限检查。[执行循环](https://github.com/iron-water/Chrix/blob/main/native/x64/Engine.cs) · [AOT 桥](https://github.com/iron-water/Chrix/blob/main/native/x64/Engine.Aot.cs) · [DynJIT](https://github.com/iron-water/Chrix/blob/main/tools/aot/aot_dynjit.h)

amd64 开发包默认使用 Chrix init 作为 PID 1。在配有 systemd 的 Ubuntu 上，常规启动可显式选择 `--init systemd`。[上手示例](https://github.com/iron-water/Chrix/wiki/Getting-Started-zh-CN#boot-ubuntu-with-systemd)

## 状态与交接

amd64 原生执行核心统一管理 vCPU 寄存器、软件 MMU、TLB 与物理代码页帧登记。访存通过 Linux 页表翻译客体虚拟地址，检查读、写、执行权限，并核对有界 RAM 范围。映射变化、自修改代码及设备写入通过地址空间和代码页帧代际影响翻译结果的复用。各 vCPU 保留自己的交接状态，在共享物理页上遵循同样的一致性检查。[受检内存](https://github.com/iron-water/Chrix/blob/main/native/g2/managed/Memory.cs) · [原生核心回归](https://github.com/iron-water/Chrix/blob/main/tests/aot/test_native_core.py)

内核在原生 Windows Fiber 上运行。托管代码在正常托管线程栈上执行，P/Invoke 经同一线程、同一栈返回，内核边界禁止直接回调 C#。托管执行器通过受检 API 访问客体 RAM，Worker 项目显式关闭 C# `unsafe`。[Worker 工程](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/Chrix.Worker.csproj) · [原生交接入口](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/Program.cs)

`jit` 模式使用当前构建与宿主支持的快路径。配套的 `XFP4` 内核和满足能力要求的宿主可以暴露 x86-64-v3 特性，包括 AVX2、FMA、BMI 和 XSAVE。旧 CPU 暴露较小的客体特性集合。翻译 DLL 缺失或不兼容时可能走保留的执行路径。复现时可核对客体 CPU 特性和实际执行计数。[amd64 ABI](https://github.com/iron-water/Chrix/blob/main/native/x64/abi.py) · [快路径选择](https://github.com/iron-water/Chrix/blob/main/native/x64/Engine.Aot.cs)

## W0–W5 执行核心里程碑

| 里程碑 | `568690b` 的实现范围 |
| --- | --- |
| **W0 · 基线与度量** | 固定代表性负载与测试输入，保留参考引擎，使用差分测试和 oracle 向量作为后续优化的验收依据。[冻结 npm 夹具](https://github.com/iron-water/Chrix/blob/main/tests/npm-install/README.md) · [amd64 指令测试工程](https://github.com/iron-water/Chrix/blob/main/tests/x64/Arithmetic.csproj) |
| **W1 · 统一原生执行状态** | 统一 amd64 寄存器、vCPU 交接、受检地址翻译和代码页帧跟踪，保留原解释器、IL、HostMath 和离线 AOT 路径的回归。[状态桥](https://github.com/iron-water/Chrix/blob/main/native/x64/Engine.Aot.cs) · [原生核心测试](https://github.com/iron-water/Chrix/blob/main/tests/aot/test_native_core.py) |
| **W2 · 可执行映射提示** | Linux 对映射、权限变化和取消映射发布有界提示，供执行核心做范围失效或安排提前翻译。提示缺失或过期时，页权限、地址空间代际及代码帧复核继续决定能否复用代码。[内核接入](https://github.com/iron-water/Chrix/blob/main/native/g3/smp-kernel.py) · [提示处理](https://github.com/iron-water/Chrix/blob/main/tools/aot/aot_exec_hints.h) |
| **W3 · 翻译缓存** | Broker 收集缓存未命中，按条件在后台生成并持久化翻译。复用按构建身份、vCPU 配置及代码页内容等信息校验。损坏或不匹配的缓存会被丢弃，运行时重新翻译或走受检路径。[Broker 缓存](https://github.com/iron-water/Chrix/blob/main/native/g3/jitcache-broker.hpp) · [缓存格式](https://github.com/iron-water/Chrix/blob/main/tools/aot/aot_jitcache.h) |
| **W4 · 64 位物理地址** | RAM 区间、物理偏移和相关长度改用 64 位。amd64 配置上限由 1536 MiB 提升到 8192 MiB，仍受宿主可用内存、提交额度及租约限制。ARM64 上限保持 1536 MiB。[RAM 访问](https://github.com/iron-water/Chrix/blob/main/native/g2/managed/Memory.cs) · [内存准入](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Admission.cs#L20-L31) |
| **W5 · 活机器** | amd64 在 Linux `KW_PARK` 和设备静止点生成检查点。新的 Worker 恢复客体 RAM、任务和设备，重建宿主资源。操作方式见[活机器](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN)。[检查点存储](https://github.com/iron-water/Chrix/blob/main/product/HotMachineStore.cs) |

Z3 等形式化验证工具用于开发期辅助核对指令翻译规则。规则启用仍以差分测试和固定 oracle 向量为门槛。运行时执行已选定的翻译逻辑，无需求解器进程。[翻译构建入口](https://github.com/iron-water/Chrix/blob/main/tools/aot/chrix_aot.py) · [形式化验证入口](https://github.com/iron-water/Chrix/blob/main/tools/aot/formal/run.py)

<a name="arm64-wasm-and-sdk-boundaries"></a>

## ARM64、Wasm 与 SDK

- **Windows x64 上的 ARM64 客体**使用独立的 ARM64 内核资产和托管执行引擎。Ubuntu、Alpine 和 Debian 工作负载使用普通启动与冷盘生命周期，live restore 当前仅支持 amd64。[ARM64 引擎](https://github.com/iron-water/Chrix/blob/main/native/g2/arm64/Arm64Vm.cs) · [软件验证](https://github.com/iron-water/Chrix/blob/main/tests/software/README.md)
- **浏览器与便携 Node Wasm**运行独立的 Wasm 内核构建和 ARM64 解释器。浏览器以来源及配置文件为范围使用 OPFS，便携 Node 使用自己的本地存储。各后端在配套资产内完成快照恢复，原生 Windows 与 Wasm 之间只能交换普通文件，磁盘与快照格式各自独立。[浏览器 SDK](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md) · [便携 Node](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md)
- **Windows SDK 与 FuFuCode**通过 Windows CLI 和 Broker 请求执行及文件操作。[FuFuCode 集成](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration-zh-CN) 在符合条件的工作区使用原生 live CLI。[Python SDK](https://github.com/iron-water/Chrix/blob/main/sdk/python/README.md) · [Windows Node SDK](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md)
