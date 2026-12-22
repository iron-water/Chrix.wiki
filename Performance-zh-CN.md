# 性能数据

[English](https://github.com/iron-water/Chrix/wiki/Performance) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 安全与限制](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN)

下表按构建版本、基线与统计口径分开汇报本机开发测量结果。数据受宿主硬件、镜像内容与缓存状态影响，**完整 G5 正式性能验收仍未收口。**

## `rc14` 本机实测（2026-12-22）

| 场景 | 实测结果 | 口径与边界 |
| --- | --- | --- |
| **PostgreSQL 模板复用**（`chrix` 隔离 Docker） | 冷创建至健康 **`183.688 s`** → 恢复 **`26.444 s`**、**`25.523 s`** | 同键空卷恢复；已有数据卷或已服务流量强制冷启动。 |
| **`npm install` 对比 WSL2**（10 对） | Chrix 中位 **`23.1545 s`**，WSL2 中位 **`2.6658 s`**，中位数比 **`8.6857`** | 独立配对样本，与下项 `agent-ops` 口径不同。 |
| **`agent-ops` 诊断套件**（11 负载 × 8 对 = 88 对） | 各负载 p50 比值几何平均 **`2.7573`** | 固定 `rc14` 清单经专用 `chrixd` 执行（`runs/rc14-ops-daemon/`）。 |
| **ARM64 30 项矩阵**（两组配对） | 总耗时中位比 **`0.9927`** 与 **`0.9565`**；就绪阶段 `+11.06 ms` / `+15.39 ms` | 仅代表本次命令与哈希样本；ARM64 不设性能对齐目标。 |
| **XWayland `xterm` 检查点采集** | **`16,587 ms`** | 含运行中 X11 客体状态采集；子机恢复后重开窗口。 |

## `568690b` 统一原生执行核心基线（2026-12-20）

### 配对 `npm install`（1 vCPU，1536 MiB，候选版 vs `426f714` 对照版）

剔除一对预热后，比值 = 候选版耗时 ÷ 对照版耗时。

| 配对 | 候选版（秒） | 对照版（秒） | 候选版 / 对照版 |
| ---: | ---: | ---: | ---: |
| 1 | 21.514 | 22.061 | 0.9752 |
| 2 | 21.477 | 22.543 | 0.9527 |
| 3 | 21.722 | 23.202 | 0.9362 |

中位比 **`0.9527`**（本组样本较 `426f714` 对照构建减少约 4.7% 耗时）。

### 单核执行计数器（`M0` `426f714` → `M2` 统一原生执行核心）

| 指标 | M0 | M2 |
| --- | ---: | ---: |
| 客体指令 | 12,066,676,949 | 12,160,627,809 |
| 托管返回 | 99,639 | 84,789 |
| 每百万条指令托管返回 | 8.2574 | 6.9724 |
| `MARKCODE` | 10,865 | 0 |
| `SMC` | 3,333 | 3,253 |
| `aot_sync_context` | 114,408 | 21,256 |

### 持续负载下的一次热分叉（4 vCPU，512 MiB）

| 计数器 | 本次结果 | 含义 |
| --- | ---: | --- |
| `requestToReadyMs` | `14,120 ms` | 从请求分叉到子机就绪的总耗时（包含捕获暂停以外的步骤）。 |
| `deltaWorkingSetBytes` | `213,995,520 B` | 分叉后父子 Broker/Worker 常驻工作集总和增量（共享页可能多进程重复计入）。 |
| `deltaPrivateBytes` | `700,628,992 B` | 同一进程组的私有提交字节增量（规划并发需同时看 RAM 与提交余量）。 |

## 复现建议

- 每次对比均应记录运行包与镜像摘要、客体架构、vCPU 核数、内存、缓存状态与退出码。
- 常用入口：[`tests/agent-ops/README.md`](https://github.com/iron-water/Chrix/blob/main/tests/agent-ops/README.md)（诊断 8 对、候选 ≥10 对、发布 ≥20 对）、[`tests/perf-matrix/README.md`](https://github.com/iron-water/Chrix/blob/main/tests/perf-matrix/README.md)、[`tests/live/busy_fork.py`](https://github.com/iron-water/Chrix/blob/main/tests/live/busy_fork.py) 与 [`tools/chrix-compare.py`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-compare.py)。
- 大内存编译回归（[`tests/software/cc1-memory.py`](https://github.com/iron-water/Chrix/blob/main/tests/software/cc1-memory.py)）已在 8 vCPU、4 GiB 与 8 GiB 配置下完成（8 GiB 写入 `5,120 MiB`）。
