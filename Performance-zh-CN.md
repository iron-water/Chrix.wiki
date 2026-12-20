# 怎样解读性能数据

[English](https://github.com/iron-water/Chrix/wiki/Performance) · [中文首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库主页](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 安全与限制](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN)

2026 年 12 月 20 日的开发记录分别测量安装耗时、活机分叉延迟和内存占用。以下是 `568690b` 开发期间的本机样本，便于核对单位、对照组和结论范围。换机器、构建或负载后需要重新测量。完整 G5 验收仍未完成。

## npm 配对样本

两侧在同一台宿主上使用 1 个 vCPU 和 1536 MiB 内存运行冻结的安装负载。对照组是基于 `426f714` 的 Chrix 构建。去掉一对预热后，每一对都用候选版耗时除以同对的对照版耗时。下表是宿主计时，单位为秒。

| 配对 | 候选版（秒） | 对照版（秒） | 候选版 / 对照版 |
| ---: | ---: | ---: | ---: |
| 1 | 21.514 | 22.061 | 0.9752 |
| 2 | 21.477 | 22.543 | 0.9527 |
| 3 | 21.722 | 23.202 | 0.9362 |

三对比值的中位数为 **0.9527**，这组样本中耗时约减少 **4.7%**。分母是另一个 Chrix 构建。要了解相对 WSL2 的表现或其他负载的速度，需要单独配对。三个计时样本也不足以描述尾部延迟。[冻结输入](https://github.com/iron-water/Chrix/blob/main/tests/npm-install/README.md) · [Ubuntu 负载](https://github.com/iron-water/Chrix/blob/main/tests/software/native-ubuntu.py)

## 持续负载下的一次热分叉

最终 amd64 运行目录的一次测试使用了 **4 个 vCPU、512 MiB 内存**。捕获父机时，客体任务持续计算并维持回环连接。子机在另一个 Worker 中恢复。

| 计数器 | 本次结果 | 含义 |
| --- | ---: | --- |
| `requestToReadyMs` | 14,120 ms | 从请求分叉到子机就绪的总耗时，包含捕获暂停之外的工作。 |
| `deltaWorkingSetBytes` | 213,995,520 B | 分叉后父子 Broker 和 Worker 的常驻工作集总和减去分叉前父机工作集。多个进程可能分别计入同一共享页。 |
| `deltaPrivateBytes` | 700,628,992 B | 同一组进程的私有提交量增量，与当前常驻的物理内存含义不同。 |

用例还核对进程延续、旧 TCP 流重置、监听复用和父子随机状态分离。规划并发时需要同时考虑可用内存与提交余量。复测前记录核数、镜像、内存和运行包文件身份。[测试与断言](https://github.com/iron-water/Chrix/blob/main/tests/live/busy_fork.py)

在源码根目录执行，按实际组装结果调整路径。需要含客体 Python 3 的 Ubuntu amd64 运行包。脚本为本轮创建临时环境目录。

```powershell
$cli = (Resolve-Path '.work/runtime-amd64/chrix.exe').Path
python -B -u tests/live/busy_fork.py --cli $cli --cpus 4 --ram 512 --out .work/busy-4c-512.json
```

## 按问题选择对照

- **命令延迟**。分别比较新建 CLI 调用与常驻会话。[Agent 采集器](https://github.com/iron-water/Chrix/blob/main/tests/agent-ops/README.md) 默认诊断档用 8 对，候选档至少 10 对，发布档至少 20 对。跳过和失败都应保留在报告中。
- **翻译策略**。注明缓存状态和 DLL 身份。[离线对照脚本](https://github.com/iron-water/Chrix/blob/main/tests/perf-matrix/w3_offline_compare.py) 比较纯 DynJIT 与混合 AOT 配置，可对保存的样本重新计算。这个对照与上方历史 npm 样本是两组不同的实验。
- **CPU、内存与 I/O**。[负载矩阵](https://github.com/iron-water/Chrix/blob/main/tests/perf-matrix/README.md) 先核对输出是否一致，再比较速率。冷缓存与热缓存、客体盘与共享目录分别汇报。耗时越低越好，吞吐量越高越好。
- **大内存**。[编译负载](https://github.com/iron-water/Chrix/blob/main/tests/software/cc1-memory.py) 在 8 个 vCPU、4 GiB 和 8 GiB 配置下均完成，8 GiB 样本写入了 5,120 MiB。这个结果验证高地址内存可用性，不能用于推算其他编译器或应用的加速比。
