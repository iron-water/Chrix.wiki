# 快速开始

[English](https://github.com/iron-water/Chrix/wiki/Getting-Started) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · CLI、SDK 与 MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK-zh-CN)

本文面向 Windows 11 x64 与本机准备好的 Ubuntu amd64 运行包。请以**普通（非提权）用户身份**打开 PowerShell 7。确认运行目录包含 `chrix.exe`、`worker/`、`x64/chrix-kernel.dll` 以及 `assets/amd64/manifest.json` 和清单引用的全部文件。框架依赖型构建另需 Windows x64 .NET 11 运行时。从源码组装运行包见[构建与测试](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN)。

## 检查运行包

```powershell
.\chrix.exe --help
.\chrix.exe host-info
```

常用环境变量（操作同一环境的多个终端需保持一致）：

| 变量 | 用途 |
| --- | --- |
| `CHRIX_HOME` | 存放具名环境、可写盘与检查点的目录。 |
| `CHRIX_ASSETS` | 显式指定 `assets/<arch>/manifest.json` 路径。 |
| `CHRIX_RUNTIME` | 显式指定匹配的 `worker/` 目录。 |
| `CHRIX_PIPE` | 显式指定 `chrixd` 的裸命名管道名（不追加 `CHRIX_HOME` 哈希后缀）。 |

## 启动离线 Ubuntu 环境

创建 `restricted --offline` 环境（无宿主目录共享、无网卡、无端口转发），并以 JIT 模式启动。前台 `start` 会占用第一个窗口：

```powershell
.\chrix.exe create wiki-demo restricted --arch amd64 --offline --cpus 1 --ram 1536
.\chrix.exe start wiki-demo jit
```

在同一运行目录打开第二个 PowerShell 窗口：

```powershell
.\chrix.exe run wiki-demo -- /usr/bin/uname -m
.\chrix.exe exec wiki-demo 'readlink /proc/1/exe'
.\chrix.exe stop wiki-demo
```

第一条应输出 `x86_64`；标准 amd64 包第二条输出 `/usr/local/lib/chrix/init`（默认 PID 1）。`shell wiki-demo` 可打开交互终端（标准 Ubuntu 镜像默认用户 `mio@NaiLoong`）。如需使用兼容镜像的 systemd：

```powershell
.\chrix.exe start wiki-demo jit --init systemd
```

## 启动单一所有者服务（`chrixd`）

所有 SDK、`Chrix.Desktop` 与 FuFuCode `ext/chrix/` 都通过 `CurrentUserOnly` 命名管道（`chrix-<SID>`，设置 `CHRIX_HOME` 时附加 16 位 SHA-256 后缀）连接 `chrixd`：

```powershell
.\chrix.exe daemon --idle-seconds 120
# 或常驻运行直至显式结束：
.\chrix.exe daemon --resident
```

`chrix daemon` 拒绝在提权会话下启动。可选参数 `--pipe NAME`、`--docker-engine NAME` 与 `--docker-isolated CONFIG` 分别用于指定隔离测试管道与启用两个独立 Docker 端点（详见 [Docker 与容器](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers-zh-CN)）。

## 接入 Windows Terminal（`tools/chrix-terminal.ps1`）

仓库内置 [`tools/chrix-terminal.ps1`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-terminal.ps1)，基于既有机制提供原生 VT ConPTY 终端体验（默认 `4 vCPU`、`1024 MiB`、`jit`、`--net-fast`、`--disk-cache durable`、`--detach-key none`）：

```powershell
# 仅打印启动计划，不实际启动虚拟机
pwsh -NoProfile -File tools/chrix-terminal.ps1 -PrintPlan

# 写入/更新 Windows Terminal 配置资料（自动备份 settings.json.bak）
pwsh -NoProfile -File tools/chrix-terminal.ps1 -InstallProfile

# 显式共享项目目录并改写宿主回环代理
pwsh -NoProfile -File tools/chrix-terminal.ps1 -ShareRw C:\Projects\MyApp -UseHostProxy
```

启动器默认 fail-closed：拒绝盘符根目录（`C:\`）、通配符转发（`0.0.0.0`）以及未显式放行的非回环转发。可用 `-PassEnv VAR` 显式透传指定变量（绝不导出整个宿主环境），用 `-EgressPolicy FILE` 启用[盲凭据代理](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK-zh-CN#盲凭据注入代理)，用 `-ComputeBridge` 暴露受控本地推理端点。宿主机存在配置时，还支持脱敏 Magpie 同步（`-NoMagpieSync` 关闭）及从 `C:\CustomPrograms\FuFuCode\fui-linux\` 按版本增量同步 Linux 版 FUI（`-NoFuiSync` 或 `-FuiLinuxRoot` / `CHRIX_FUI_LINUX_ROOT` 控制）。

## 体验 live 模式

确认 `wiki-demo` 已停止后，以 `--detach` 启动（等待客体代理就绪后返回）：

```powershell
.\chrix.exe live start wiki-demo --detach
.\chrix.exe live status wiki-demo
.\chrix.exe live exec wiki-demo --id hello --cwd / -- /bin/echo ready
.\chrix.exe stop wiki-demo
```

进一步了解检查点、分叉、恢复、9P 共享、端口发布与取消，请见[活机器](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN)。

## 常见启动排查

| 现象 | 排查项 |
| --- | --- |
| `--help` 正常，但 `create` 找不到镜像 | 检查 `assets/<arch>/manifest.json` 及其引用文件；`CHRIX_ASSETS` 必须指向清单文件本身。 |
| 内核或 shim 加载失败 | 确认使用同一次构建的匹配产物（amd64 用 `x64/chrix-kernel.dll`，ARM64 用 `worker/chrix-kernel.dll`，均为 Windows x64 PE DLL）。 |
| `chrixd` 拒绝启动 | `chrix daemon` 必须在非提权用户会话运行。 |
| 环境显示 busy | 先执行 `chrix stop NAME`，再切换启动模式或修改停机配置。 |
| 大内存请求被拒 | 运行 `chrix host-info` 核对宿主准入上限与可用提交内存余量。 |
| 第二个终端看不到环境 | 确认两个终端使用同一 Windows 用户、`CHRIX_HOME`、`CHRIX_PIPE`、运行包与资产。 |
