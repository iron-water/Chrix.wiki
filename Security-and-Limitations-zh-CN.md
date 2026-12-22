# 安全与限制

[English](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 常见问题](https://github.com/iron-water/Chrix/wiki/FAQ-zh-CN)

**`7ee3e8d`（`rc14`/`rc14p`）仅供本机可信开发负载使用。** 系统在 Broker 边界把 Worker 视为不可信组件，以 Windows AppContainer 提供纵深隔离。正式独立安全审查尚未完成，请勿将其用于运行外部不可信恶意代码或多租户生产环境。

## 安全边界总览

| 边界 | 当前控制措施 |
| --- | --- |
| **`chrixd` 控制与 Docker 管道** | 拒绝提权会话；显式受保护 DACL（`CurrentUserOnly`）、byte 模式命名管道（`chrix-<SID>`）、`instanceId`/`expectedId` 乐观并发；双 Docker 管道独立且绝不修改 `docker_engine`。 |
| **Worker 进程** | 零能力 Windows AppContainer + Job 对象限额，与 `chrixd` 和 Broker 生命周期分离。 |
| **托管代码与客体内存** | `AllowUnsafeBlocks=false`（C# 禁止用 `unsafe` 指针直访客体内存）；托管代码仅在正常托管线程栈运行（内核不直接回调 C#）；DynJIT 严格遵循 W^X。 |
| **共享、端口与授权** | 默认关闭显式授权；`restricted --offline` 零共享、零网络、零转发。9P 重验卷序列号 + 128 位文件 ID 并阻断越界符号链接；禁用通配监听（`0.0.0.0`/`*`），非回环或特权端口需显式 opt-in。 |
| **密钥与出站代理** | `SecretVault` 用 Windows DPAPI（CurrentUser + 显式 ACL）加密落盘；`SecretEgressProxy` 仅在 Broker 内存持密，对持密钥规则选择性终止 TLS，抗 SSRF/链路本地/DNS 重绑定，禁用自动重定向。 |
| **内核微隔离** | Landlock v11、BPF syscall 验证器（无 BPF JIT）、修复后的 x86-64 `seccomp` ABI、三层开关受控 `io_uring`（拒收 `SQPOLL`/`NO_MMAP`/`IOPOLL`/`ZCRX`），以及 `CHRXACT1` 将客体→宿主 `vsock 4040` 限定到初始命名空间 `CAP_SYS_ADMIN`。 |
| **显示、声音与算力桥** | 默认关闭并按运行代授权（`vsock 4044`、`4046`、`4047`、`4043`）；Wayland 仅做受检分片像素复制（不映射整段 RAM）；剪贴板仅限授权 UTF-8 文本；`Chrix.Ui` 向扩展恒传 `audio = null`。 |
| **事件与任务预算** | 内核事件默认关闭并在入队前脱敏；任务预算执行 cgroup v2 `freeze`/`kill`，并拒绝不可可靠归属的块/网卡任务预算（`-32003`）。 |
| **行为审计沙盒** | 离线零网只读沙盒（[`AuditSandbox.cs`](https://github.com/iron-water/Chrix/blob/main/product/AuditSandbox.cs)），当前仅在本地可信合成样本验证，面向外部不可信输入待正式安全签署。 |

## 检查点数据

热检查点包含客体 RAM、可写内核状态与磁盘 overlay，可能含有敏感数据。元数据 JSON 由绑定当前用户的 Windows DPAPI 封印（校验归属与完整性，**不加密**原始 RAM/内核/磁盘 bank）；打开时逐一校验字节长度与 SHA-256 及匹配架构/运行包。请仅保存在受信任的本地账户目录中，不要外传诊断转储。

## 开放关口

| 关口 / 发现项 | 状态 |
| --- | --- |
| **Docker Desktop 实机共存（G5）** | **开放。** 测试宿主无 Docker Desktop 进程、服务、管道或 `desktop-linux` context；复验见 `tests/oci/amd64/integration.py --smoke --require-desktop`。 |
| **`rc14p` 首次整机回放 RAM 差异（G8）** | **开放。** `rc14p-whole` 首次回放终态 RAM 摘要不一致（执行边界、退休指令与虚拟时间一致）；后续 4 份新录制 20 次回放与 12 轮诊断均无差异，根因未定位。 |
| **G5 正式性能验收** | **开放。** `rc14` 与 `568690b` 的本机结果仅覆盖各自采样场景。 |
| **干净 Windows 主机验收** | **开放。** 禁用硬件虚拟化、普通用户账户下的全链路验收待完成（[`tests/clean-host/checks.md`](https://github.com/iron-water/Chrix/blob/main/tests/clean-host/checks.md)）。 |
| **独立安全审查** | **开放。** 待功能与性能基线稳定后集中执行。 |
| **依赖、许可证与再分发审查** | **开放。** 公开发布完整二进制包与客体镜像前必须完成。 |
| **已知能力边界** | Wayland 像素传输仍为受检复制（未零拷贝）；任务级块/网卡流量不可归属；ARM64 客体 GUI 未测；不支持 Windows on Arm 宿主；VirGL 仅限显式有限路径。 |

## 许可证

仓库根目录 [`LICENSE`](https://github.com/iron-water/Chrix/blob/main/LICENSE) 为自定义 **`APACHE2.0NC-1.0`**（第 10 条含 Anthropic 排除条款）。组装运行包或分发时，请同时核对逐文件 SPDX 标识、适用的 [`COPYING`](https://github.com/iron-water/Chrix/blob/main/COPYING)（GPLv2）、[`native/g2/NOTICE.md`](https://github.com/iron-water/Chrix/blob/main/native/g2/NOTICE.md) 以及客体发行版与第三方声明。
