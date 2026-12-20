# FuFuCode 集成

[English](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration) · [中文首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库主页](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 架构](https://github.com/iron-water/Chrix/wiki/Architecture-zh-CN)

Chrix 提供可选适配器源码，可接入单独的 FuFuCode 工作树。适配器使用 FuFuCode 公开的工作区和命令契约，通过 Chrix CLI 操作 amd64 客体。工作区流程需要兼容的 FuFuCode 宿主构建、配套的 Chrix 运行包、可用的客体工作区挂载后端和客体 Git。[Host 接入](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/README.md) · [Workspace 契约](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/README.md)

| 适配器 | 职责 |
| --- | --- |
| **Workspace** | 提供 `chrix` 工作区分叉 provider。创建和复用已安装依赖的客体基线，从基线恢复任务视图，并提供历史和客体侧 `GitCandidate` API。[分叉 provider](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode/ChrixWorkspaceForkProvider.cs) |
| **Shell** | 通过 `chrix live exec` 和 `chrix live cancel` 实现 `ISandboxExecutionService` 与 `ICommandProcess`，保留 stdout、stderr 及客体命令的退出结果。[Shell 契约](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Shell/README.md) |
| **Host** | 提供注册源码、模板和按调用解析的命令 provider。符合条件的 Chrix 托管视图通过客体 shell 运行 `run_command`。[Host 注册](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/Chrix.FuFuCode.Host/ChrixHostIntegration.cs) |

## 应用 Host 适配器

在 Chrix 源码根目录，将 `$fuFuRoot` 指向兼容的 FuFuCode 工作树。`status` 和 `apply --dry-run` 检查锚点与应用状态。`apply` 复制三组适配器源码并插入五段带标记的模板。锚点缺失或重复时，脚本会报错并停止。应用后重新构建该 FuFuCode 宿主。[应用脚本](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/apply_fufucode.py) · [注册点和回退契约](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/README.md)

```powershell
$fuFuRoot = 'C:\src\FuFuCode'
python -B -u integrations/FuFuCode/Host/apply_fufucode.py status --fufucode $fuFuRoot
python -B -u integrations/FuFuCode/Host/apply_fufucode.py apply --dry-run --fufucode $fuFuRoot
```

先检查试运行结果，保存已有改动。下两条命令会**修改并构建独立的 FuFuCode 工作树**。

```powershell
python -B -u integrations/FuFuCode/Host/apply_fufucode.py apply --fufucode $fuFuRoot
dotnet build (Join-Path $fuFuRoot 'src/FuFuCode.Daemon/FuFuCode.Daemon.csproj') -c Release
```

用 `python -B -u integrations/FuFuCode/Host/apply_fufucode.py revert --fufucode $fuFuRoot` 移除脚本管理的插入块和已复制适配器文件。[回退实现](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/apply_fufucode.py)

## 显式启用并选择 provider

集成默认关闭。在启动已接入 FuFuCode 宿主的进程环境中设置以下变量。`FUFUCODE_CHRIX` 接受 `1`、`true`、`on`、`yes`。`CHRIX_EXE` 可以是 `chrix.exe` 或 `chrix.dll` 的路径，缺省时使用 `PATH` 上的 `chrix`。`CHRIX_HOME` 透传给 Chrix CLI 以选择环境数据目录。[工作区环境选项](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/integrations/FuFuCode/Workspace/Chrix.FuFuCode/ChrixWorkspaceOptions.cs#L12-L54)

```powershell
$env:FUFUCODE_CHRIX = '1'
$env:CHRIX_EXE = 'C:\chrix-runtime\chrix.exe'
$env:CHRIX_HOME = 'C:\chrix-data\fufucode'
```

在项目的 `.fumo/workspace.json` 中选择 `chrix` provider，保留已有的其他工作区配置。接着通过该 provider 创建并打开 FuFuCode 工作区视图。只有以登记过的 Chrix 视图根或其子目录为工作区的会话使用客体命令路由。直接打开 Windows 检出目录及使用其他 provider 的会话走 FuFuCode 普通命令路径。[视图识别](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/integrations/FuFuCode/Host/Chrix.FuFuCode.Host/ChrixHostIntegration.cs#L63-L89)

```json
{
  "provider": "chrix"
}
```

<a name="workspace-and-command-behavior"></a>

## 工作区与命令行为

1. **基线**按仓库、提交、依赖配置、安装命令与客体路径建键。首次创建时将 Git bundle 上传到客体，检出目标提交，执行项目配置的依赖安装，生成 `baseline` 检查点后关机。命中时复用该标签。客体维护独立的 Git 检出和覆盖盘，基线流程不需要授权 9P 共享。依赖必须能在所用镜像和能力配置内安装。[基线实现](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode/ChrixBaselines.cs)
2. **任务视图**从基线的检查点恢复到独立子环境，再将客体目录投影到宿主视图根。客体根优先取 `FUFUCODE_CHRIX_GUEST_ROOT`，其次取 CLI 返回的 `root`，最后使用 `/root/workspace`。[工作区生命周期](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode/ChrixWorkspaceForkProvider.cs) · [客体根优先级](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/integrations/FuFuCode/Workspace/Chrix.FuFuCode/ChrixWorkspaceOptions.cs#L38-L54)
3. **命令**将宿主视图内的 cwd 映射到客体工作区，把命令文本作为客体 shell 的 `-c` 单个参数。默认用 `/bin/sh`，或使用 `FUFUCODE_CHRIX_GUEST_SHELL` 指定的客体绝对路径。显式 `sh`、`bash` 选择对应 Linux 程序。已识别的 Chrix 视图若有绑定缺失、cwd 越界或指定 `pwsh`、`powershell`、`cmd`、`git-bash` 等宿主 shell，命令直接报错，宿主不会代为执行。[命令路由](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/Chrix.FuFuCode.Host/ChrixGuestCommandProvider.cs)
4. **取消和输入**通过活动执行 ID 调用 `live cancel`，由客体代理终止进程组。取消未确认时适配器返回错误。单次客体调用上限 120 秒，允许最多 64 个参数，单参数至多 4095 UTF-8 字节，argv 元数据上限 12 KiB。Shell 适配器使用空 stdin 与客体命令环境，stdout 和 stderr 分开返回。[Shell 行为](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Shell/README.md) · [参数边界](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/GuestProgram.cs#L11-L20)

`ChrixWorkspaceHistory` 提供检查点和恢复，`ChrixWorkspaceView` 在客体生成包含基础提交、二进制补丁与变更文件列表的 `GitCandidate`。调用方需要显式接入这些 API。当前 Host 模板已接线工作区分叉注册和命令路由，FuFuCode 默认时间线和发布路径的接线仍待完成。[Workspace API](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/README.md) · [Host 集成限制](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/README.md)

<a name="build-and-verify-the-adapters"></a>

## 构建与验证

Workspace 和 Host 工程需要兼容的 FuFuCode 源码。默认查找相邻工作树，也可用 MSBuild 的 `FuFuCodeRoot` 属性指定。下列设置将该路径传给直接构建及 Python 测试运行器启动的 MSBuild 进程。Shell 和 Host 测试使用假 Chrix CLI。Workspace 测试也有使用真实运行包、挂载及客体命令的 `--live` 工作流。[Workspace 测试工程](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode.Tests/Chrix.FuFuCode.Tests.csproj) · [Host 工程](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/Chrix.FuFuCode.Host/Chrix.FuFuCode.Host.csproj) · [真实工作区回归](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode.Tests/RealWorkflow.cs)

```powershell
$env:FuFuCodeRoot = $fuFuRoot
$workspaceTests = 'integrations/FuFuCode/Workspace/Chrix.FuFuCode.Tests/Chrix.FuFuCode.Tests.csproj'
dotnet build $workspaceTests -c Release
dotnet run --project $workspaceTests -c Release --no-build
dotnet build integrations/FuFuCode/Host/Chrix.FuFuCode.Host/Chrix.FuFuCode.Host.csproj -c Release
python -B -u integrations/FuFuCode/Shell/tests/run_tests.py
python -B -u integrations/FuFuCode/Host/tests/run_tests.py
```

运行真实 Workspace 示例时，将 `CHRIX_EXE` 指向准备好的 Chrix 运行包中的 `chrix.exe`，使用独立的 `CHRIX_HOME`，并在构建后执行 `dotnet run --project $workspaceTests -c Release --no-build -- --live`。

本机记录显示 Workspace 23 项、Shell 18 项、Host 5 项通过。单独的 Workspace 双任务实测覆盖同一基线复用、挂载、检查点、恢复与客体 `GitCandidate`。Host 模板已在兼容的 FuFuCode 工作树编译通过。完整的 FuFuCode 宿主 `run_command` 到真实客体入口仍待端到端复验。[Workspace 实测入口](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode.Tests/RealWorkflow.cs) · [Host 测试范围](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/README.md)
