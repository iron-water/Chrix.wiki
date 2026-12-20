# 安全与限制

[English](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations) · [中文首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库主页](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 常见问题](https://github.com/iron-water/Chrix/wiki/FAQ-zh-CN)

**`568690b` 面向本机可信开发负载。** Broker 将 Worker 视为需要隔离的组件，使用 Windows 进程边界做纵深防御。当前构建及其完整边界仍待独立安全审查。公网不可信负载和面向第三方的恶意代码托管超出当前支持范围。[项目状态](https://github.com/iron-water/Chrix/blob/main/README.md)

## 宿主访问与客体执行

| 边界 | 当前控制 |
| --- | --- |
| Worker 进程 | 原生启动器验证零能力、非提权的 AppContainer 令牌，并用 Job 约束进程数、内存和退出回收。Broker 与 Worker 分别持有各自生命周期和显式授予的宿主资源。[Worker 隔离](https://github.com/iron-water/Chrix/blob/main/native/g3/isolated-process.cpp) · [运行时所有权](https://github.com/iron-water/Chrix/blob/main/native/g3/runtime-owner.cpp) |
| Broker、文件与网络 | 本地控制通道按当前用户和环境实例绑定。Broker 核验宿主目录、读写模式、网络和转发授权。快速开始中的 `restricted --offline` 示例未启用这些访问。[环境策略](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L23-L75) · [本地控制](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Control.cs#L10-L43) |
| 客体内存和翻译代码 | 软件 MMU 检查范围、页权限和代际。在线翻译页遵守 W^X，写入与执行分阶段。C# 通过受检 API 访问客体 RAM，并在托管线程栈上运行。[受检内存](https://github.com/iron-water/Chrix/blob/main/native/g2/managed/Memory.cs) · [DynJIT](https://github.com/iron-water/Chrix/blob/main/tools/aot/aot_dynjit.h) |
| 虚拟设备 | Worker 验证队列布局、描述符范围和归属。检查点捕获协调所有 vCPU 与活动 DMA 到达静止点。[Virtio](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/Virtio.cs) · [设备和快照状态](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/HotState.cs) |
| Agent 工具 | MCP 操作受本地 Broker 与指定环境的授权约束。FuFuCode 客体命令路由要求显式启用并进入 Chrix 托管视图。已识别的 Chrix 视图中，非法绑定和越界路径会使请求失败。[MCP 入口](https://github.com/iron-water/Chrix/blob/main/product/Mcp.cs) · [FuFuCode Host](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/Chrix.FuFuCode.Host/ChrixHostIntegration.cs) |

`restricted` 界定较少的宿主能力，可显式配置只读共享，并拒绝可写共享或入站端口转发。`trusted` 允许配置范围更广的资源访问。这两个名称描述能力配置，两者当前都用于可信负载。Live 路径另外拒绝宿主目录共享、端口转发及规定外的宿主授权。运行期间的 `revoke` 影响当前实例。停机后可用 `configure` 更新持久授权。[配置规则](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L43-L89) · [Live 准入](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L111-L136) · [撤权入口](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Program.cs#L217-L220)

<a name="checkpoint-data"></a>

## 检查点数据

Live 检查点保存客体 RAM、可写内核状态、设备状态和覆盖盘。这些文件可能包含会话凭据、应用数据或其他私密信息，应保存在可信的本地账户范围内，诊断副本也按同样的敏感性处理。Windows DPAPI 保护的是绑定当前用户的元数据摘要。RAM 和磁盘等状态文件按各自的长度、SHA-256 与身份校验，应按可能包含明文数据处理。[检查点存储与校验](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/HotMachineStore.cs#L14-L70)

恢复要求源环境身份一致，根镜像、initramfs、内核、shim、vCPU 和内存拓扑均匹配。新 Worker 为子环境建立独立的受限资源绑定。旧 Fiber 栈、句柄、CLR 对象和进程内 JIT 状态都在恢复边界之外，已建立的 TCP 流在子机上重置。恢复前校验文件长度、摘要、格式及链接属性。校验失败会中止启动并清理该次子环境。[恢复准备](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/HotMachineStore.cs#L139-L160) · [子环境准入](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Branching.cs#L1092-L1122) · [活机器](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN#what-resumes)

<a name="open-gates"></a>

## 未完成门禁

| 门禁 | 剩余验收 |
| --- | --- |
| **G5 性能签署** | 使用固定夹具、可重复的冷热条件、同口径配对测量和正确性检查，完成全场景矩阵。当前实测覆盖部分场景。 |
| **干净 Windows 机器验收** | 在无虚拟化支持或关闭虚拟化的干净 Windows x64 机器上，以普通用户验证离线启动、执行、关机和清理。 |
| **独立安全审查** | 功能与性能收口后，独立审查确切的运行包和策略。范围包含 Broker 授权、进程隔离、代码翻译、设备并发、文件与网络授权及畸形状态处理。 |
| **依赖、许可与再分发审查** | 对确切二进制、客体发行版、运行时、第三方依赖、声明与对应源码完成复核，再确定公开分发范围。 |
| **ARM64 live restore** | ARM64 客体继续使用冷盘流程。原生 live 检查点恢复当前只适用于 amd64。 |

[项目说明](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [本机验证](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN#local-validation-record)

## 源码与运行包条款

源码仓库提供许可证文件，内核、衍生代码、发行版组件和辅助工具各有适用的 SPDX 标识或第三方声明。公开源码树与本地组装包包含的组件不同。完整运行包的发布和再分发审查仍待完成。[LICENSE](https://github.com/iron-water/Chrix/blob/main/LICENSE) · [COPYING](https://github.com/iron-water/Chrix/blob/main/COPYING) · [AArch64 来源声明](https://github.com/iron-water/Chrix/blob/main/native/g2/NOTICE.md) · [打包输入与声明](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md)

根目录 [LICENSE](https://github.com/iron-water/Chrix/blob/main/LICENSE) 使用自定义 `APACHE2.0NC-1.0`，第 10 条载有 Anthropic 排除条款。请同时核对各文件的 SPDX 标识与第三方声明。
