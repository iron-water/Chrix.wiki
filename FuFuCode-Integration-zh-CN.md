# FuFuCode 接入

[English](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 架构详解](https://github.com/iron-water/Chrix/wiki/Architecture-zh-CN)

自 P2（`7ee3e8d`）起，早期仓库内的补丁模板（`integrations/FuFuCode/`）已**移除**，改为通用的 [`provider-v1`](https://github.com/iron-water/Chrix/blob/main/api/provider-v1/README.md) 扩展契约。Chrix 适配器现位于 FuFuCode 宿主仓的 `ext/chrix/` 目录，并通过 [`Chrix.Sdk`](https://github.com/iron-water/Chrix/blob/main/sdk/dotnet/README.md)（Machine API v1）与 `chrixd` 通信。

## 架构与扩展边界

- **按会话选择执行 provider**：FuFuCode 从 `ext/chrix/` 以集合槽位加载 `IWorkspaceForkProvider`（`Name = "chrix"`）与 `ISessionSandboxExecutionService`（`ProviderId = "chrix"`）。未绑定会话保持原有宿主执行器；已绑定会话通过 `[guestShell, "-c", originalCommand]` 把 `run_command` 路由到固定客体实例，当绑定过期、卸载或不可用时**失败关闭**（绝不回落至宿主）。
- **实例身份守卫**：所有绑定操作均传 `expectedId`（`Machine.instanceId`），防止同名删除重建竞态（冲突返 `-32005`）。
- **工作区投影（非 9P 共享）**：客体工作树为权威真源，`fs.mount` 将 `guestRoot` 投影到宿主受管 NTFS `ViewRoot`（ProjFS 或 CloudFiles），双端身份核验通过后才置 `Ready`，支持检查点、恢复与客体侧 `GitCandidate` 枚举。
- **共享管理界面**：FuFuCode 工作区页面嵌入 [`ui/Chrix.Ui`](https://github.com/iron-water/Chrix/blob/main/ui/Chrix.Ui/README.md) 同款 `ChrixManagementView` 并接入 `IChrixWorkspacePolicy`（且 `audio = null`，扩展不可触达独立桌面端音频接口）。
- **非 Windows 宿主**：直接报告 Chrix provider 不可用，不触发 `Chrix.Sdk`。

## 锁注册表键（默认全为 `Free`）

[`api/provider-v1/contract.json`](https://github.com/iron-water/Chrix/blob/main/api/provider-v1/contract.json) 声明 **21 个锁键**，由 FuFuCode 现有锁存储（全局/项目/会话层）统一治理：

- **机器参数**：`chrix.machine.arch`、`chrix.machine.cpus`、`chrix.machine.image`、`chrix.machine.live`、`chrix.machine.ramMiB`
- **资源与授权**：`chrix.shares`、`chrix.ports`、`chrix.network.egress`、`chrix.hostCommands`、`chrix.sharedMemory`、`chrix.computeBridge`
- **事件与预算**：`chrix.events.enabled`、`chrix.events.writePrefixes`、`chrix.events.retentionSeconds`、`chrix.budget.cpuTimeNs`、`chrix.budget.memoryBytes`、`chrix.budget.retiredInstructions`、`chrix.budget.diskWriteBytes`、`chrix.budget.networkRxBytes`、`chrix.budget.networkTxBytes`、`chrix.budget.onExceed`

守护服务引导与端点、提权/WinTun/密钥材料、原始授权定义、Docker context、图形/剪贴板/音频以及整机回放控制均**不纳入**智能体可改设置。

## 在 Chrix Terminal 内运行 FuFuCode FUI

除 `provider-v1` 外，[`tools/chrix-terminal.ps1`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-terminal.ps1) 还支持通过 Windows Terminal ConPTY 直接运行 Linux `.NET 11` 版 `fui` + `FumoHost`：

- **Magpie 网关脱敏同步**：读取 `%LOCALAPPDATA%\FuFuCode\chrix-magpie-sync.json`（缺失时回退 `settings.json` 中的 `Magpie` 段），剥离密钥与模型选择并将回环地址重写为 `host.chrix.internal`，以 `0600` 原子合入客体 `~/.local/share/FuFuCode/settings.json` 且保留客体自选模型（`-NoMagpieSync` 关闭）。
- **`linux-x64` FUI 自动增量同步**：比对客体 `/opt/fufucode-fui/.current` 与宿主 `C:\CustomPrograms\FuFuCode\fui-linux\current.txt`（可用 `-FuiLinuxRoot` / `CHRIX_FUI_LINUX_ROOT` 覆写或 `-NoFuiSync` 关闭）。版本一致零传输直接跳过；不一致时经 `chrix upload` 传 `.tar.gz` 并原子切换 `/opt/fufucode-fui/current` 与 `/usr/local/bin/{fui,FumoHost}`，保留上一版本供回滚。

## 契约与端到端验证

```powershell
# 离线契约与线形就绪校验
python -B api/provider-v1/check_contract.py --require-wire-readiness

# FuFuCode provider 端到端测试（amd64 / arm64）
python -B -u tests/provider-v1/e2e/run.py --bundle $bundle --arch amd64
python -B -u tests/provider-v1/e2e/run.py --bundle $bundle --arch arm64 --manifest $arm64GitManifest

# ConPTY 终端启动 + Magpie / FUI 自动同步测试
python -B -u tests/linux-apps/f04_fui_launch_test.py --runtime $rt --assets $assets
```

`rc14p` 本机验收已在真实 `FumoHost` 上跑通 **amd64 与 ARM64 双架构**（分支创建、140 文件枚举与末页回读、绑定客体路由、未绑定宿主路由、CPU 锁拦截、卸载失败关闭、微内核 11 项、补充向量 9 项与派发前取消连续 12 次）。ARM64 最小镜像需配合 [`tests/provider-v1/e2e/arm64_git.py`](https://github.com/iron-water/Chrix/blob/main/tests/provider-v1/e2e/arm64_git.py) 构建的 Git 模板。
