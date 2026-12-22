# 活机器

[English](https://github.com/iron-water/Chrix/wiki/Live-Machine) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · Docker 与容器](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers-zh-CN)

Chrix 的 live 模式保存客体 RAM、可写 Linux 内核状态（`KW_PARK`）与静默后的设备状态，让运行中的环境能在新的 Windows Worker 中恢复。自 P1 与 P8（`rc14`/`rc14p`）起，热恢复已覆盖 **amd64 与 ARM64 双架构**（ARM64 已实测 2 vCPU / 4096 MiB），并支持记录和重验已授权的 9P 共享、已发布端口与宿主授权引用。[live-v1 契约](https://github.com/iron-water/Chrix/blob/main/api/live-v1/README.md) · [HotMachineStore](https://github.com/iron-water/Chrix/blob/main/product/HotMachineStore.cs)

## 启动、检查点、分叉与恢复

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

ARM64 只需配合对应资产与内核（`worker/chrix-kernel.dll`）传入 `--arch arm64`。两次 `cat` 均应从客体 tmpfs 输出 `ready`。`checkpoint` 保持父机继续运行；`fork` 将父机当前状态分叉为子机（可选尾参数指定可复用标签）；`restore` 在父机停机后仍可从已有标签启动子机；`live drop` 停止并删除子机，保留父机与具名检查点。

`live status` 返回 `running`、`processState`、`restored`、`backend` 与 `workerPid`；恢复后的子机应看到 `processState: true` 与 `restored: true`。

## 9P 共享、端口与宿主授权（P1）

按 [`api/live-v1/checkpoint.schema.json`](https://github.com/iron-water/Chrix/blob/main/api/live-v1/checkpoint.schema.json) 与 Machine API v1（`share.*`、`port.*`、`permissions.*`）：

- **9P 共享（`shares[]`）**：元数据只记录槽位、挂载标签、客体路径、权限上限（`ro`/`rw`）、`grantRef`、`rootIdentity`（卷序列号 + 128 位文件 ID）、`msize`、活动 FID 与 QID 缓存，绝不写入宿主路径。恢复时在锚定根句柄上重新校验目录身份与祖先路径，拒绝被替换的根或越界符号链接。分叉**不会**对宿主目录做 CoW 拷贝；由 `rw` 收紧到 `ro` 时原写 FID 会转为 stale。
- **已发布端口（`ports[]`）**：仅记录具体 IPv4 TCP/UDP 绑定（`hostAddress`、`hostPort`、`guestPort`），禁止通配地址。`snapshot.fork` **不继承宿主监听**，需在子机重新 `port.publish`；`snapshot.restore` 默认 `onPortConflict: fail`（`-32005`），仅在显式请求 `allocate` 时改配新端口。
- **宿主授权（`grants[]`）**：仅保存 `hostCommands`、`egress`、`sharedMemory` 与 `compute` 的不透明不可变 `grantRef`（绝不含密钥、令牌或凭据槽内容）。恢复后的有效权限严格取「检查点上限 ∩ 源实例当前未撤销授权 ∩ 当前策略/锁 ∩ 调用方收紧」的交集，已撤销授权不会复活。

元数据为 UTF-8 JSON（上限 16 MiB），经绑定当前用户的 Windows DPAPI 封印；RAM、内核、状态与磁盘 bank 逐一核对长度、SHA-256、运行包匹配与架构编号（amd64=`62`、arm64=`183`）。

## 运行与取消客体命令

```powershell
# 终端 1
.\chrix.exe live exec wiki-live --id example-sleep -- /bin/sleep 60
# 终端 2（同一 Windows 用户、CHRIX_HOME 与运行包）
.\chrix.exe live cancel wiki-live --id example-sleep
```

`--id` 为 1–64 个 ASCII 字符（`[A-Za-z0-9._-]`，以字母或数字开头），`--cwd` 为客体绝对路径，`--timeout` 范围 1–120 秒，`--stdin` 上限 48 KiB（大二进制无长度上限传输请走 `chrixd` 的 `exec.run` / `fs.write`）。取消会终止客体进程组并返回 `130`。

## 冷盘 CoW 分支与秒级回滚

当允许重启（或做智能体命令级多分支试错）时，[`product/Branching.cs`](https://github.com/iron-water/Chrix/blob/main/product/Branching.cs) 提供停机整盘 CoW 克隆（ReFS `FSCTL_DUPLICATE_EXTENTS_TO_FILE` 块克隆 / NTFS 稀疏拷贝），并校验 ext4 超级块与 SHA-256：

```powershell
.\chrix.exe branch checkpoint work clean
.\chrix.exe branch checkpoints work
.\chrix.exe branch fanout work 3 --prefix try- --from-snapshot clean --group exp1
.\chrix.exe branch list work --group exp1
.\chrix.exe branch promote try-1 --target work --backup-label before-promote --discard-siblings
.\chrix.exe rollback work clean --keep-backup
.\chrix.exe branch prune work --group exp1
```

分支默认 `restricted --offline` 且不继承宿主共享与端口转发。`fanout` 支持 1–16 个隔离并行分支并在中途失败时回滚；`promote` 按字典序持有双独占租约原子替换 `overlay.ext4`，保留目标环境的 `instanceId` 与授权。

## 恢复项与重置项对照

| 检查点内 | 恢复 / 分叉后 |
| --- | --- |
| 客体 RAM、vCPU 状态、`KW_PARK` 内核可写状态 | 新 Worker 映射 COW 段并继续运行 Linux 任务与 PID。 |
| 静默后的 virtio 队列与可写盘 | 设备重新绑定，子机获得独立可写 overlay。 |
| 9P 根身份、FID/QID、端口元组、`grantRef` | 重验目录身份；分叉清零监听（恢复按策略重绑）；授权取当前策略交集。 |
| 网络连接与随机源 | 已建立 TCP 流重置，监听套接字保留，`boot_id` 与熵源轮换。 |
| 宿主 Fiber、句柄、JIT 缓存、vsock 流 | 在新 Worker 中重建；Wayland/音频/Docker vsock 流按 transport-reset 断开并在新租约/epoch 下重连。 |

提示：存在活动 cgroup v2 `EXE1` 任务准入或已配置任务预算时，热检查点会被冲突拒绝，以防通过分叉/恢复绕过预算。详见[观测与回放](https://github.com/iron-water/Chrix/wiki/Telemetry-and-Replay-zh-CN)。
