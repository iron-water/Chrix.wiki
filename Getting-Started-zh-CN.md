# 快速开始

[English](https://github.com/iron-water/Chrix/wiki/Getting-Started) · [中文首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库主页](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · CLI、SDK 与 MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK-zh-CN)

本页示例面向 Windows 11 x64。请使用普通用户权限打开 PowerShell，并准备可信的本地 Ubuntu amd64 运行包。保持 `chrix.exe`、`worker/`、`x64/` 和 `assets/amd64/` 的配套布局。只有源码时，可以先编译 CLI 查看帮助，实际启动需要[构建与测试](https://github.com/iron-water/Chrix/wiki/Build-and-Test-zh-CN)列出的 Native Worker、内核及镜像输入。

## 检查运行包

框架依赖型开发包需要 Windows x64 .NET 11 运行时。

在运行包根目录执行。

```powershell
.\chrix.exe --help
.\chrix.exe host-info
```

默认读取 `assets/amd64/manifest.json`。清单记录 initramfs、只读根镜像、空白可写覆盖盘的文件名和 SHA-256。采用自定义布局时，`CHRIX_ASSETS` 指向匹配的清单文件，`CHRIX_RUNTIME` 指向 Worker 目录。`CHRIX_HOME` 指定具名环境和可写盘的存放位置。操作同一环境的终端应使用同一 Windows 用户及同一组路径设置。[CLI 路径和帮助](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Program.cs#L7-L47) · [清单与环境](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L23-L45)

## 启动离线 Ubuntu

以下命令使用新环境名 `wiki-demo`。`create` 建立环境记录和独立可写盘。示例中的 `restricted --offline` 使用本地镜像，且未配置宿主目录共享、网卡或端口转发。[环境创建](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L59-L75)

在第一个 PowerShell 窗口中执行。`start` 在前台运行，保留该窗口。

```powershell
.\chrix.exe create wiki-demo restricted --arch amd64 --offline --cpus 1 --ram 1536
.\chrix.exe start wiki-demo jit
```

普通 amd64 开发包默认使用 Chrix init。启动完成后，在另一个 PowerShell 窗口进入同一运行包目录执行下列命令。前两条预期依次输出 `x86_64` 和 `/usr/local/lib/chrix/init`。[启动参数](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L118-L136) · [客体 init 选择](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/native/x64/ubuntu-boot.c#L316-L319)

```powershell
.\chrix.exe run wiki-demo -- /usr/bin/uname -m
.\chrix.exe exec wiki-demo 'readlink /proc/1/exe'
.\chrix.exe stop wiki-demo
```

`run` 接收 `--` 后的客体绝对程序路径及逐项参数。`exec` 接收一段客体命令文本。运行时可以用 `chrix shell wiki-demo` 接入交互终端。`stop` 请求客体关机，环境记录和可写盘保留供下一次启动。[命令分派](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Program.cs#L126-L132) · [关机实现](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L149-L150)

<a name="boot-ubuntu-with-systemd"></a>

## 使用 systemd 启动 Ubuntu

确认 `wiki-demo` 已经停止，镜像包含 systemd 后，在第一个窗口运行下列命令。

```powershell
.\chrix.exe start wiki-demo jit --init systemd
```

第二个窗口中再运行 `.\chrix.exe exec wiki-demo 'readlink /proc/1/exe'`，应输出 `/usr/lib/systemd/systemd`。继续前运行 `.\chrix.exe stop wiki-demo`。[systemd 验收脚本](https://github.com/iron-water/Chrix/blob/main/tests/software/native-systemd.py)

## 试用 live 模式

停止 `wiki-demo` 后，在同一窗口执行。`live start ENV` 默认前台运行。加 `--detach` 会启动后台 Broker，并在客体通过就绪探测后返回。最后一条预期输出 `ready`。[live 启动实现](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/LiveCli.cs#L55-L112)

```powershell
.\chrix.exe live start wiki-demo --detach
.\chrix.exe live status wiki-demo
.\chrix.exe live exec wiki-demo --id hello --cwd / -- /bin/echo ready
```

Live 启动采用该环境在 `create` 或停机 `configure` 时保存的 vCPU 和内存设置。本例在创建时已保存 1 个 vCPU 和 1536 MiB。结束本例时请运行 `.\chrix.exe stop wiki-demo`。[活机器](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN)的检查点示例使用另一个环境名。[资源默认值](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L125-L128)

## 排查启动问题

| 现象 | 检查项 |
| --- | --- |
| 能显示帮助，`create` 找不到镜像 | 确认 `amd64` 清单及其引用的文件齐全。若设置了 `CHRIX_ASSETS`，其值应指向清单文件。 |
| 内核或 shim 加载失败 | 核对 CLI、Worker、shim 和内核来自兼容构建，amd64 客体内核位于 `x64/` 槽位。 |
| 环境提示忙或锁定 | 先用 `chrix list` 查看状态。对 live 环境可用 `chrix live status NAME`。切换启动模式前先停止已有实例。 |
| 大内存请求被拒绝 | 用 `host-info` 检查可用物理内存、提交额度和准入上限。降低 `--ram` 或结束其他实例后再重试。 |
| 另一个窗口找不到环境 | 核对 Windows 用户、`CHRIX_HOME` 和运行包路径是否一致。 |

[内存准入](https://github.com/iron-water/Chrix/blob/main/product/Admission.cs) · [环境记录与租约](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L23-L45)
