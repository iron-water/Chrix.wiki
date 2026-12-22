# 架构详解

[English](https://github.com/iron-water/Chrix/wiki/Architecture) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 构建与测试](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN)

## 分层系统架构（`7ee3e8d`，P0–P8）

```text
客户端：CLI · MCP · .NET/Python/Node SDK · Chrix.Desktop / Chrix.Ui · FuFuCode ext/chrix · Docker CLI
   │
   ▼  CurrentUserOnly 命名管道：chrix-<SID>（Machine API v1）| chrix-engine-<SID> | chrix-docker-<SID>
chrixd（product/Daemon）— 机器目录、能力握手、事件流与双 Docker 端点的唯一所有者
   │
   ▼  内部每机 Broker 管道（非公开接口）
Broker（product/Broker.cs）— 准入、租约、9P、SecretVault/EgressProxy、ComputeBridge、DPAPI 检查点
   │
   ▼  私有资源通道 + virtio-vsock（4040–4047）
Worker（native/g3，零能力 AppContainer）— 原生 shim、适配 Linux PE 内核、virtio 设备、CPU 引擎
```

- **控制面（`chrixd`，P0）**：独占拥有机器登记、能力协商、`instanceId`/`expectedId` 守卫、单次原始字节数据流、内存事件后缀与双 Docker 端点（`product/Docker/`）。
- **Broker**：执行宿主策略，管理磁盘 overlay、9P 共享（锚定根句柄校验卷序列号 + 128 位文件 ID）、IPv4 端口转发、DPAPI `SecretVault` 与选择性 TLS `SecretEgressProxy`、`HostComputeBridge`、`RangeImageStore`、`Capsule` 与热检查点存储。
- **Worker**：在零能力 Windows AppContainer 与 Job 对象中运行适配的 Linux 内核（经 Kbuild 构建并打包为 Windows x64 PE DLL）。SMP 使用真实 Windows 线程与每 vCPU 状态；托管代码禁止 `unsafe`（`AllowUnsafeBlocks=false`），仅在正常托管线程栈上经受检接口访问客体内存，内核绝不直接回调 C#。

## 私有 `virtio-vsock` 端口映射（`native/g3/managed/Vsock.cs`）

| 端口 | 用途 |
| ---: | --- |
| `4040` | 控制与客体代理（带 `CHRXACT1` 的内核仅允许初始命名空间 `CAP_SYS_ADMIN` 连接） |
| `4041` | 授权宿主命令 |
| `4042` | 有界共享内存（`ShmStore`，JSON + `"CSHM"` 192 KiB 二进制帧） |
| `4043` | 本地算力桥接（`"CBIO"` 48 KiB 流式帧） |
| `4044` | Wayland / XWayland 显示中继（`CWLD` v1） |
| `4045` | 私有 Docker 引擎中继（`chrix-engine` HTTP/1.1 → 客体 `dockerd`） |
| `4046` | 声音中继（`AUD1` v1 → Windows WASAPI） |
| `4047` | 显式授权的有限 VirGL 路径 |

## 执行核心与内核里程碑

amd64 引擎（[`native/x64/`](https://github.com/iron-water/Chrix/blob/main/native/x64/)）通过 [`tools/aot/aot_dynjit.h`](https://github.com/iron-water/Chrix/blob/main/tools/aot/aot_dynjit.h) 按严格 W^X 把客体指令翻译为受检宿主代码，结合软件 MMU、物理帧代际 SMC 检查、XMM/YMM 惰性同步、shim-Fiber 快速桥、每地址空间 `chrix_tlb_gen` ASID 与可选 Broker 缓存（[`jitcache-broker.hpp`](https://github.com/iron-water/Chrix/blob/main/native/g3/jitcache-broker.hpp)）；C# 解释器、IL 块、HostMath 与离线 AOT 保留为回退路径。

- **W0–W5（统一原生执行核心）**：统一寄存器/vCPU 状态、可执行映射提示、持久化翻译缓存、64 位物理偏移（amd64 内存上限提升至 **8192 MiB**）与 `KW_PARK` 热检查点/分叉/恢复。
- **P4–P5 引擎与 I/O 优化**：内联 FMA3/F16C/VGATHER/VEX AES-NI/AVX2、14 槽 XMM/YMM 寄存器缓存、受检 Slab-0 `REP MOVS/STOS`、消除 4c–8c SMP 编译锁/TLB 风暴、句柄相对 1 MiB 9P I/O、零 LOH `virtio-blk` 批处理（`--disk-cache durable|unsafe`）、事件驱动 RX 门铃唤醒与整页 `jitcache` 批量物化。
- **内核加固与原语**：开放 x86-64 `containers` 配置（`cgroup v2`、namespaces、`OVERLAY_FS`、`VETH`/`BRIDGE`、`nftables`）、**Landlock v11**、完整 BPF syscall 验证器（无 BPF JIT）、修复后的 x86-64 `seccomp` ABI（`AUDIT_ARCH_X86_64`）、三层开关受控 `io_uring`（编译期 `CHRIX_IO_URING`、启动参数 `chrix.io_uring=`、sysctl；拒绝 `SQPOLL`/`NO_MMAP`/`IOPOLL`/`ZCRX`）、`CHRXEVT1` 有界事件批次与 `CHRXACT1` cgroup v2 任务计量。

## P0–P8 产品层模块对照

| 编号 | 模块 | 关键目录 / 文件 |
| --- | --- | --- |
| **P0** | `chrixd`、Machine API v1 与多语言 SDK | `product/Daemon/`、`api/machine-v1/`、`sdk/{dotnet,python,js,browser}/` |
| **P1** | 热共享、端口与宿主授权 | `api/live-v1/`、`product/Live{Grants,Metadata,Ports}.cs`、`product/HotMachineStore.cs` |
| **P2** | FuFuCode `provider-v1` 扩展 | `api/provider-v1/`、`tests/provider-v1/`（运行时在 FuFuCode `ext/chrix/`） |
| **P3** | Docker 引擎模式（`chrix-engine`） | `api/docker-v1/`、`product/Docker/Engine/` |
| **P4** | Docker 隔离模式（`chrix`） | `product/Docker/Isolated/` |
| **P5** | 桌面管理界面（`Chrix.Ui` / `Chrix.Desktop`） | `ui/Chrix.Ui/`、`ui/Chrix.Desktop/` |
| **P6** | Wayland、XWayland、声音与 VirGL | `api/{wayland,audio}-v1/`、`ui/Chrix.{Wayland,Audio}/`、`product/VirglRuntime.cs` |
| **P7** | 事件、预算与确定性整机回放 | `api/events-v1/`、`product/Replay*.cs`、`native/g3/event-task.h`、`tests/telemetry/` |
| **P8** | ARM64 兼容层对齐 | `native/g2/arm64/`、`product/HotMachineStore.cs`（machine `183`） |

## ARM64 与 Wasm 边界

- **Windows x64 上的 ARM64 客体**：使用独立 ARM64 资产与 PE 内核（`worker/chrix-kernel.dll`，machine `183`），已对齐热恢复、双 Docker 端点与 `provider-v1`（不设性能对齐目标；暂不支持 Windows on Arm 宿主）。
- **Wasm（浏览器与便携 Node）**：独立 ARM64 Wasm 内核与解释器，使用 OPFS/本地存储与独立快照格式，握手返回 Wasm 子集能力。
