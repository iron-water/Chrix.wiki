# 观测与回放

[English](https://github.com/iron-water/Chrix/wiki/Telemetry-and-Replay) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · FuFuCode 接入](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration-zh-CN)

P7 为智能体提供三项观测与确定性能力：内核/生命周期事件流（`events-v1`）、基于真实 cgroup v2 的任务计量与预算（`EXE1`/`EXA1`/`EXA2`），以及单 vCPU 离线整机确定性回放。[`events-v1` 契约](https://github.com/iron-water/Chrix/blob/main/api/events-v1/README.md) · [`ACCOUNTING.md`](https://github.com/iron-water/Chrix/blob/main/tests/telemetry/ACCOUNTING.md)

## 内核与生命周期事件流（`events-v1`）

- **默认关闭且强制脱敏**：`events.configure {enabled, writePrefixes?, retentionSeconds?, expectedId?}` 默认不采集内核事件；生产者在入队前即移除 `argv`、`env`、`cwd`、程序名、路径、IP/端口、URL/DNS、输出与密钥：
  - `kernel.exec`：新程序映像成功提交时发出（仅含 TGID，不含命令文本）。
  - `kernel.connect`：客体主动 TCP IPv4/IPv6 连接建立时发出一次，仅报告地址族与类别（`loopback`、`linkLocal`、`private`、`other`）。
  - `kernel.fileWrite`：匹配最多 8 个显式前缀的常规文件写入完成时发出（仅含 `prefixIndex`、`captureRevision`、`bytesWritten`）。
- **原生交接（`CHRXEVT1`）**：在安全 vCPU handoff 处复制定长 304 字节批次（最多 8 条），不阻塞 vCPU，也不直接回调托管代码。
- **游标、保留与缺口**：经原控制连接以 `events.item` 推送（游标 `{epoch, seq}`，十进制字符串）。内存仅保留连续后缀（按机 `retentionSeconds` `1..86400` 或全局 `4096` 条 / `8 MiB` 先到先淘汰）；慢客户端或溢出以 `stream.gap`（`retention`、`epochChanged`、`sourceLoss`、`ownerLoss`）显式标记而不反压生产者。

## 任务计量与预算（`EXE1`/`EXA1`/`EXA2`）

在携带 `CHRXACT1` 标记的 amd64 内核（同时将客体到宿主 `AF_VSOCK:4040` 的 connect 限定到初始命名空间 `CAP_SYS_ADMIN`）上，给 `exec.run`、`exec.spawn` 或 `pty.open` 传入 `taskId` 会经 `clone3(CLONE_INTO_CGROUP)` 将任务及其子代放入独立 cgroup v2 叶组 `/sys/fs/cgroup/chrix-exe1/<accountingId>`，并以 `FILEID_KERNFS` 句柄核验身份。

| 指标 | 整机作用域 | 任务作用域（`EXA1`/`EXA2`） |
| --- | --- | --- |
| `cpuTimeNs` | 全部 vCPU 线程的系统计费 CPU 时间之和 | 叶组 `cpu.stat` `usage_usec` 增量 |
| `retiredInstructions` | 跨引擎汇总的客体用户态退休指令数 | 协商 `EXA2` 后提供（标志位 32） |
| `memoryBytes` | 已计费客体内存 gauge | 叶组开启 memcg 时的 `memory.current` |
| `diskWriteBytes` / `networkRxBytes` / `networkTxBytes` | 虚拟设备字节计数 | **不可归属**（配置对应任务预算将被拒绝 `-32003`） |

- **停控动作**：`pause` 写 `cgroup.freeze` 并复核 `frozen=1`；`terminate` 写 `cgroup.kill` 并复核 `populated=0`；`budget.resume` 复核当前限额后再解冻；清除预算不会隐式解冻。
- **`rc14p` 实测**：CPU 与退休指令超限均成功暂停任务并推送通知，清限后恢复；`5.5 s`、`8 s`、`9.5 s` 三档停驻实报 `5,768 ms`、`8,181 ms`、`9,654 ms`，任务均正常退出。
- 存在活动任务准入或已配置任务预算时，热检查点会被冲突拒绝，防止通过 fork/restore 绕过预算。

## 单 vCPU 离线整机回放

[`tests/replay/real.py`](https://github.com/iron-water/Chrix/blob/main/tests/replay/real.py) 验证单 vCPU 离线 amd64（`384 MiB`、冷启动）确定性回放引擎（`replay.record` / `stop` / `list` / `start` / `drop`，独立于事件流）：

- 录制 128 KiB 客体负载与外部输入，回放比对执行边界、客体 RAM 摘要、设备、控制台输出及副盘摘要；每轮正测均配一次篡改负测。
- **`rc14`/`rc14p` 实测收据**：

| 收据目录 | 记录数 | 终态边界 | 正常回放 | 篡改首次分歧索引 |
| --- | ---: | ---: | --- | ---: |
| `rc14-whole` | 13,353 | 283,712 | 1/1 通过 | 13,352 |
| `rc14-whole-final` | 13,472 | 286,336 | 1/1 通过 | 13,471 |
| `rc14p-whole` | 13,302 | 282,688 | **失败：终态 RAM 摘要不同** | 未执行 |
| `rc14p-stable-a` | 13,422 | 284,992 | 5/5 通过 | 13,421 |
| `rc14p-stable-b` | 13,475 | 286,080 | 5/5 通过 | 13,474 |
| `rc14p-stable-c` | 13,221 | 280,768 | 5/5 通过 | 13,220 |
| `rc14p-post-host` | 13,504 | 287,232 | 5/5 通过 | 13,503 |

**开放问题**：首次 `rc14p-whole` 失败时，执行边界、退休指令数与虚拟时间均一致，仅终态 RAM 摘要不同；另行执行的 12 轮诊断（逐轮比对 93,632 页摘要与规范化 Fiber 引用）及后续 4 份新录制的 20 次正式回放均通过（组件测试 43 项亦通过）。由于原始差异未复现且失败运行副盘已被驱动回收，**根因仍保持开放**。
