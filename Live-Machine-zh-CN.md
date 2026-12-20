# 活机器

[English](https://github.com/iron-water/Chrix/wiki/Live-Machine) · [中文首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库主页](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · FuFuCode 接入](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration-zh-CN)

W5 允许运行中的 amd64 环境保存客体进程状态，并在新的 Windows Worker 中续跑。源环境完成捕获后继续运行，分叉或恢复的子环境有独立的实例 ID 和可写覆盖盘。创建和恢复检查点时使用同一 Windows 用户、同一 `CHRIX_HOME` 与兼容的 amd64 运行包及镜像资产。[Live CLI](https://github.com/iron-water/Chrix/blob/main/product/LiveCli.cs) · [分叉与恢复实现](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Branching.cs#L1063-L1126)

## 启动、保存检查点与分叉

示例创建全新的 `restricted --offline` amd64 环境。Live 启动会拒绝宿主目录共享、端口转发和不符合 live 契约的额外宿主授权。vCPU 和 RAM 在 `create` 或停机 `configure` 时设置。`live start ENV` 默认前台运行，可在另一终端执行控制命令。加 `--detach` 会启动后台 Broker，并在客体能响应请求后返回。[Live 准入](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L111-L136) · [前台及后台启动](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/LiveCli.cs#L55-L112)

**清理提醒**　下面的 `live drop` 会删除本例创建的两台子机及其写入。父环境和具名检查点会保留。

```powershell
.\chrix.exe create wiki-live restricted --arch amd64 --offline --cpus 2 --ram 512
.\chrix.exe live start wiki-live --detach
.\chrix.exe live status wiki-live
.\chrix.exe live exec wiki-live --id mark --cwd / -- /bin/sh -c 'printf ready > /dev/shm/wiki-marker'
.\chrix.exe live checkpoint wiki-live baseline
.\chrix.exe live checkpoints wiki-live
.\chrix.exe live fork wiki-live wiki-task-a
.\chrix.exe live exec wiki-task-a --id verify-a --cwd / -- /bin/cat /dev/shm/wiki-marker
.\chrix.exe live drop wiki-task-a
.\chrix.exe stop wiki-live
.\chrix.exe live restore wiki-live baseline wiki-task-b
.\chrix.exe live exec wiki-task-b --id verify-b --cwd / -- /bin/cat /dev/shm/wiki-marker
.\chrix.exe live drop wiki-task-b
```

两次 `cat` 应输出 `ready`。标记写在客体 tmpfs 中，子机能读取它表明客体内存得到恢复。[黑盒测试](https://github.com/iron-water/Chrix/blob/main/tests/live/live_machine_test.py)

| 子命令 | 行为 |
| --- | --- |
| `checkpoint ENV LABEL` | 发布新的不可变检查点。源环境从静止点恢复并继续提供服务。 |
| `checkpoints ENV` | 列出当前环境的 live 检查点及标签。 |
| `fork ENV CHILD [NEW-LABEL]` | 捕获运行中源机的当前状态，并启动新子机。给出尚未使用的 `NEW-LABEL` 会保留本次创建的检查点。复用已有标签使用 `restore`。 |
| `restore ENV LABEL CHILD` | 从已有标签恢复到全新的 Worker 和子环境。源环境可以已经关机。 |
| `drop CHILD` | 停止并移除 live 子分支及其可写状态。需要以后恢复时，保留持有标签的源环境。 |

`live status` 返回 `running`、`processState`、`backend` 等字段。运行中的实例另有 `restored` 和 `workerPid`。`fork`／`restore` 结果中的 `processState: true` 与子机状态中的 `restored: true` 可共同确认客体曾从检查点恢复。运行中的源机也会报告 `processState: true`，表示该实例可以保存活态。[状态实现](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/HotMachineStore.cs#L114-L124) · [分叉返回值](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Branching.cs#L1113-L1117)

## 执行与取消客体命令

`live exec` 由调用方提供 `--id`，在同一运行实例中避免与执行中的命令重复。ID 为 1–64 个 ASCII 字符，首字符是字母或数字，其余也可使用 `-`、`_` 或 `.`。`--cwd` 为客体绝对路径，默认 `/`。`--` 后是客体绝对程序路径和字面 argv。需要 shell 解释时，显式调用 `/bin/sh -c`。标准输出、标准错误分流并保留客体退出码。超时允许 1–120 秒，默认 120 秒。使用 `--stdin` 可传入最多 48 KiB，发送完成后关闭输入以开始执行。[CLI 参数与传输](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/LiveCommand.cs#L19-L119) · [客体命令封装](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/GuestProgram.cs#L9-L41)

按上节步骤停机后，在第一个终端重新启动源环境并运行长命令。等待期间，在第二个终端以同一用户、相同环境目录和执行 ID 发出取消。

```powershell
.\chrix.exe live start wiki-live --detach
.\chrix.exe live exec wiki-live --id example-sleep -- /bin/sleep 60
```

```powershell
.\chrix.exe live cancel wiki-live --id example-sleep
```

取消管道同时绑定当前 Windows 用户、环境实例 ID 和执行 ID。客体代理终止对应进程组，原 `live exec` 退出码为 `130`。找不到活动执行项或取消管道不可用时，`live cancel` 报错。示例完成后可用 `.\chrix.exe stop wiki-live` 关机。[取消实现](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/LiveCommand.cs#L94-L159)

<a name="what-resumes"></a>

## 快照中的状态

| 对象 | 恢复行为 |
| --- | --- |
| 客体 RAM、每 vCPU 的边界记录与 Linux 内核可写状态 | Linux `KW_PARK` 提供任务恢复点。子 Worker 在固定地址映射校验过的写时复制 section（Windows 内存映射区），从客体恢复点续跑。已运行的任务、PID 和 tmpfs 数据可随之恢复。 |
| 设备队列与磁盘 | 参与捕获的 vCPU 已到达边界，并且设备没有活动 DMA。恢复时校验队列布局与归属，重新连接设备，子机使用独立的可写盘。 |
| 环境和运行包身份 | 绑定源实例、根镜像、initramfs、内核、shim、RAM 和 CPU 拓扑。恢复检查各状态文件的长度和 SHA-256，以及当前 Windows 用户的 DPAPI 元数据封印。 |
| 客体网络 | 子机重置已建立的 TCP 流。在支持的范围内保留客体监听 socket，由客户端重新连接。子机轮换 `boot_id` 并更新随机状态。 |
| 宿主资源 | 子 Worker 新建 Windows Fiber、句柄、IPC 和进程内 JIT 状态。检查点排除原有宿主能力授权。 |

Broker 将 RAM、内核、设备和磁盘状态写入暂存目录，数据齐全后通过重命名发布。可用时通过内核空闲页位图跳过未使用 RAM。恢复会拒绝不匹配、损坏或形状非法的检查点，失败时清理此次创建的目标。客体 RAM 和盘可能含凭据，数据处理边界见[安全与限制](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN#checkpoint-data)。[检查点存储](https://github.com/iron-water/Chrix/blob/main/product/HotMachineStore.cs) · [快照格式](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/HotState.cs) · [原生恢复边界](https://github.com/iron-water/Chrix/blob/main/native/g3/live-machine.h)

<a name="cold-disk-workflow-and-local-evidence"></a>

## 冷盘流程与验证

普通 `snapshot`／`restore` 与 `branch checkpoint`／`branch rollback` 在停机后保存磁盘，下一次启动重新建立客体进程。ARM64 继续使用冷盘流程。Wasm 快照有独立契约，amd64 live 的当前恢复范围是同一 Windows 用户的本机兼容构建。跨机器迁移、通用快照交换和 ARM64 live restore 继续留待后续。[冷盘实现](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L151-L224) · [Wasm 快照](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md)

本机回归验证了父机继续运行、父子写盘隔离、tmpfs 和活跃任务恢复、二次恢复、取消及损坏状态拒绝。双 vCPU、512 MiB 的持续负载中，父子都完成计算，子机产生不同随机样本，旧回环 TCP 流重置后测试监听仍能接收新连接。测试命令和范围见[构建与测试](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN#local-validation-record)。[生命周期黑盒](https://github.com/iron-water/Chrix/blob/main/tests/live/live_machine_test.py) · [持续负载分叉](https://github.com/iron-water/Chrix/blob/main/tests/live/busy_fork.py)
