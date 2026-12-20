# CLI、SDK 与 MCP

[English](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK) · [中文首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库主页](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 活机器](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN)

以下示例连接到**同一台已经启动的 Windows 原生客体**，用 `/usr/bin/sort` 对两行输入排序。预期标准输出依次为 `alpha` 和 `beta`，标准错误为空，退出码为 `0`。请使用带 `/usr/bin/sort` 的 Ubuntu 镜像。便携 Wasm 的接口请看[浏览器指南](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md)和 [Node 指南](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md)。

## 准备一个环境

用普通 Windows 用户启动 PowerShell 7。按构建产物替换路径与占位符，设置本次会话使用的三个变量。SDK 示例要求 `CHRIX_BUNDLE` 指向含有清单的包。从可信构建者处独立获取清单的预期 SHA-256。`CHRIX_HOME` 必须是运行包目录**以外**的可写目录。CLI 和 SDK 应使用相同用户及环境目录。参见[打包输入](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md)和 [Python 适配器](https://github.com/iron-water/Chrix/blob/main/sdk/python/chrix.py)。

```powershell
$env:CHRIX_BUNDLE = 'C:\chrix\bundle'
$env:CHRIX_HOME = 'C:\chrix\sdk-home'
$env:CHRIX_BUNDLE_PIN = '<inventory SHA-256 from the builder>'
$cli = Join-Path $env:CHRIX_BUNDLE 'chrix.exe'
& $cli list
```

使用**新名称**和含 amd64 资产的运行包时执行下列两条命令。已有运行中的 `sdk-demo` 时跳过创建与启动。仅使用 CLI 时也可用解包后的开发运行目录。

```powershell
& $cli create sdk-demo restricted --arch amd64 --offline
& $cli live start sdk-demo --detach
```

## PowerShell

```powershell
"beta`nalpha" | & $cli run sdk-demo --stdin -- /usr/bin/sort
$LASTEXITCODE
```

PowerShell 管道按文本传输。需要逐字节传输时请用下方 SDK 示例。`--` 分隔 Chrix 选项和客体程序。程序与 `--cwd` 都使用 Linux 绝对路径。`run` 原样传递参数。受信脚本需要管道、变量展开或重定向时，显式调用 `/bin/sh -c` 或使用 `exec ENV 'command'`。把外部输入作为独立参数传递。

要取消长命令，在一个终端运行第一行，在相同用户、环境目录和 `$cli` 路径的另一个终端中运行第二行。请在等待结束前取消。

```powershell
& $cli live exec sdk-demo --id wait-1 --timeout 90 -- /bin/sleep 60
& $cli live cancel sdk-demo --id wait-1
```

`live cancel` 返回 `0` 表示取消请求已送到本地管道。找不到匹配执行或管道不可用时返回 `2`。被中断的 `live exec` 可返回 `130`。并发调用请使用不同 ID。ID 长度为 1–64 个 ASCII 字符，以字母或数字开头，后续还可使用点、下划线和连字符。[取消实现](https://github.com/iron-water/Chrix/blob/main/product/LiveCommand.cs)

## Python 3.11 及以上版本

在源码根目录执行 `$env:PYTHONPATH = (Resolve-Path sdk/python).Path`，用同一会话中的 Python 执行下列示例。退出 `connect` 上下文时会关闭 MCP 通道，Broker 继续运行。[Python 用法与生命周期](https://github.com/iron-water/Chrix/blob/main/sdk/python/README.md)

```python
import os
from chrix import Runtime

runtime = Runtime(os.environ['CHRIX_BUNDLE'], os.environ['CHRIX_HOME'],
                  os.environ['CHRIX_BUNDLE_PIN'])
with runtime.connect('sdk-demo') as guest:
    code, out, err = guest.run('/usr/bin/sort', stdin=b'beta\nalpha\n')
    assert (code, out, err) == (0, b'alpha\nbeta\n', b''), (code, out, err)
    print(out.decode(), end='')
```

## Node.js 22 及以上版本

把示例保存为源码根目录下的 `.mjs` 文件，以便相对导入生效。`session.run` 接受 `Buffer` 和可选的 `AbortSignal`。即使执行失败也应关闭会话。[JavaScript 实现](https://github.com/iron-water/Chrix/blob/main/sdk/js/chrix.mjs)

```javascript
import assert from 'node:assert/strict'
import { Runtime } from './sdk/js/chrix.mjs'

const runtime = await Runtime.open({
  bundle: process.env.CHRIX_BUNDLE,
  home: process.env.CHRIX_HOME,
  inventorySha256: process.env.CHRIX_BUNDLE_PIN
})
const session = await runtime.connect('sdk-demo')
try {
  const { code, stdout, stderr } = await session.run('/usr/bin/sort', [], {
    stdin: Buffer.from('beta\nalpha\n')
  })
  assert.equal(code, 0, stderr.toString())
  assert.equal(stderr.length, 0)
  assert.equal(stdout.toString(), 'alpha\nbeta\n')
  process.stdout.write(stdout)
} finally {
  await session.close()
}
```

## 使用标准输入输出的 MCP 接口

将客户端的启动程序设置为 `chrix.exe` 的绝对路径，参数为 `["mcp", "sdk-demo"]`，并传递相同的 `CHRIX_HOME`。初始化后通过 `tools/list` 查看与实例绑定的工具。以下 JSON 是 `tools/call` 请求中的 `params` 对象。[服务端分派](https://github.com/iron-water/Chrix/blob/main/product/Mcp.cs)

```json
{
  "name": "guest_run",
  "arguments": {
    "environment": "sdk-demo",
    "path": "/usr/bin/sort",
    "args": [],
    "cwd": "/",
    "stdinBase64": "YmV0YQphbHBoYQo=",
    "timeout": 30
  }
}
```

先检查通信错误，再解码工具结果。`guest_run` 返回 `exit`、`stdoutBase64` 和 `stderrBase64`。`guest_branch` 的热操作包括 `hotcheckpoint` 加 `label`、`hotfork` 加 `branch` 和可选新 `label`、`hotrestore` 加 `label` 和 `target`，以及用于列举的 `hotsnapshots`。普通 `checkpoint` 动作用于停机磁盘。

## 限制与收尾

| 输入 | 原生结构化命令上限 |
| --- | --- |
| 程序名后的参数 | 64 个，每个最多 4095 个 UTF-8 字节，不能包含 NUL |
| 编码后的参数元数据 | 12 KiB，含工作目录和长度字段 |
| 标准输入 | 每次请求 48 KiB |
| 超时 | 1–120 秒 |
| 大文件 | 用 `upload` 和 `download` 写入新目标。MCP 单次读取和创建文件限制为 64 KiB。 |

准确边界见 [GuestProgram.cs](https://github.com/iron-water/Chrix/blob/main/product/GuestProgram.cs)。清单校验失败时，核对可信摘要和包版本。找不到实例时，优先确认各客户端使用的环境目录是否一致。若环境由本例启动，结束后可以停机。磁盘会保留到下次启动。

```powershell
& $cli stop sdk-demo
```
