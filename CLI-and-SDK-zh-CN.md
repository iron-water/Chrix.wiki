# CLI、SDK 与 MCP

[English](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 活机器](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN)

Chrix 通过每用户单一常驻服务 `chrixd` 对外提供 [Machine API v1](https://github.com/iron-water/Chrix/blob/main/api/machine-v1/README.md)（`openrpc.json`，共 **76 个方法、216 个 schema 与 1 类通知** `events.item`）。CLI、MCP 服务、.NET 11、Python、Node.js SDK、`Chrix.Desktop` 以及 FuFuCode 扩展均经由 Windows `CurrentUserOnly` byte 模式命名管道连接同一所有者。

## Machine API v1 传输与并发语义

- **管道命名**（`chrixd` 与全部 SDK 严格一致）：显式 `--pipe` / `pipeName` 优先；其次原样使用 `CHRIX_PIPE`；否则取 `chrix-<SID>`，当 `CHRIX_HOME` 非空时追加 `-<SHA-256(UTF8(UPPER(去尾斜杠规范路径)))前16位小写hex>`。
- **帧格式**：4 字节无符号小端长度头（`1..262144` 字节）+ 严格 UTF-8 JSON-RPC 2.0 对象（按名 `params`，禁用 batch 数组）。
- **握手**：首帧必须为 `initialize {major:1}` → `{major:1, capabilities:[...]}`；能力列表绑定当前连接，客户端按能力降级而不乐观调用未声明能力（`-32003`）。
- **乐观并发**：每台 `Machine` 带非零 32 位小写十六进制 `instanceId`（stop/start 不变，删除重建/fork/restore 轮换）；绑定实例的调用传 `expectedId`，不匹配原子拒绝 `-32005`。
- **单次原始字节流**：`stream.open({direction:"upload"|"download"})` 返回 `{streamId, pipeName}`，供 `exec.*`、`pty.*`、`fs.read/write`、`shm.read/write`、`guest.fetch` 传输任意大小二进制数据（绕过 JSON 帧与 Base64 上限）。须**先连接数据管道再发送 RPC**；客户端 EOF 结束上传，服务端 EOF 结束下载。

连接 SDK 前先启动 `.\chrix.exe daemon --idle-seconds 120`（或 `--resident`）。

## .NET 11 SDK（`Chrix.Sdk`）

零依赖 `net11.0` 类库（`sdk/dotnet/Chrix.Sdk.csproj`，`AllowUnsafeBlocks=false`），内置与 `openrpc.json` 同步的本地能力闸门、双工并发、取消与原始流接口。[`.NET SDK 文档`](https://github.com/iron-water/Chrix/blob/main/sdk/dotnet/README.md)

```csharp
using System.Text;
using Chrix.Sdk;

await using var client = await MachineClient.ConnectAsync();
var created = await client.CallAsync("machine.create", new { name = "sdk-demo" });
var id = created.GetProperty("instanceId").GetString();
await client.CallAsync("machine.start", new { name = "sdk-demo", expectedId = id });

var (stdoutId, stdout) = await client.OpenStreamAsync("download");
var readTask = Task.Run(async () =>
{
    using var buf = new MemoryStream();
    await stdout.CopyToAsync(buf);
    return buf.ToArray();
});
var result = await client.CallAsync("exec.run", new {
    name = "sdk-demo", expectedId = id, argv = new[] { "/bin/echo", "hi" }, stdout = stdoutId
});
await stdout.DisposeAsync();
Console.WriteLine($"{Encoding.UTF8.GetString(await readTask).Trim()} exit={result.GetProperty("exit").GetInt32()}");
```

## Python 3.11+ SDK

纯标准库零依赖客户端（`sdk/python/chrix.py`），直连 Machine API v1（不再拉起 `chrix.exe`），并保留基于 `MachineClient` 的 `Runtime` / `Environment` 兼容层。[Python SDK 文档](https://github.com/iron-water/Chrix/blob/main/sdk/python/README.md)

```python
from chrix import MachineClient

with MachineClient.connect() as client:
    print(client.major, sorted(client.capabilities))
    vm = client.machine_create("sdk-demo", cpus=2, ram_mib=512)
    client.machine_start("sdk-demo", expected_id=vm["instanceId"])
    code, out, err = client.exec_run(
        "sdk-demo", ["/usr/bin/sort"], stdin=b"beta\nalpha\n", capture_stdout=True
    )
    assert (code, out, err) == (0, b"alpha\nbeta\n", b"")
    client.machine_stop("sdk-demo", expected_id=vm["instanceId"])
    client.machine_delete("sdk-demo", expected_id=vm["instanceId"])
```

## Node.js 22+ 与浏览器 Wasm SDK

零依赖 `sdk/js/chrix.mjs` 提供 `MachineClient`（Windows 原生命名管道）及独立的 `PortableMachine` Wasm 后端（`sdk/js/portable.mjs`）。浏览器 SDK（`sdk/browser/`）基于 OPFS 运行 ARM64 Wasm 内核，并以 `initialize({major:1})` 宣告 Wasm 子集能力（`arch.arm64`、`wasm.run`、`wasm.files`、`wasm.snapshot`、`wasm.guestHttp`、`wasm.browser`、`wasm.console`）。[Node SDK 文档](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md) · [浏览器 SDK 文档](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md)

```javascript
import { MachineClient } from './sdk/js/chrix.mjs';

const client = await MachineClient.connect();
await client.machine.create({ name: 'sdk-demo' });
await client.machine.start('sdk-demo');
try {
  const { exit, stdout, stderr } = await client.exec.run('sdk-demo', ['/usr/bin/sort'], {
    cwd: '/tmp', stdin: Buffer.from('beta\nalpha\n'), timeoutMs: 30000,
  });
  if (exit !== 0) throw new Error(stderr.toString());
  process.stdout.write(stdout);
} finally {
  await client.machine.stop('sdk-demo');
  await client.machine.delete('sdk-demo');
  await client.close();
}
```

## MCP（stdio）

将 MCP 客户端指向 `chrix.exe` 并传参 `["mcp", "sdk-demo"]` 及一致的 `CHRIX_HOME`（省略环境名 `["mcp"]` 仅列出环境）。通过 `tools/list` 枚举绑定的工具，如 `guest_run`、`guest_session`、`guest_fetch`、`guest_branch`（含冷盘 `checkpoint`/`rollback` 与热模式 `hotcheckpoint`/`hotfork`/`hotrestore`/`hotsnapshots`）。[`product/Mcp.cs`](https://github.com/iron-water/Chrix/blob/main/product/Mcp.cs)

## 扩展 CLI 能力

### 盲凭据注入代理

避免将 API 密钥放入客体内存、`/proc/*/environ`、Worker 进程或磁盘镜像。[`SecretVault.cs`](https://github.com/iron-water/Chrix/blob/main/product/SecretVault.cs) 使用 Windows DPAPI（CurrentUser 域 + 显式用户 ACL）加密存放在 `%CHRIX_HOME%\.secrets\vault.json`；[`SecretEgressProxy.cs`](https://github.com/iron-water/Chrix/blob/main/product/SecretEgressProxy.cs) 在 Broker 内仅对命中密钥规则的 HTTPS 目标选择性终止 TLS 并动态注入凭据（`strict` 默认 fail-closed 或 `inject-only`；非密钥白名单域名走纯 TCP 盲隧道透传；重定向绝不泄漏凭据）。

```powershell
.\chrix.exe secret set OPENAI_KEY --from-env OPENAI_API_KEY
.\chrix.exe start work jit --egress-policy .\policy.json --egress-mode strict --egress-block-direct
.\chrix.exe egress status work
.\chrix.exe revoke work egress
```

### 本地算力桥接（`vsock 2:4043` + `ShmStore 2:4042`）

在不直通 GPU/NPU 内核驱动的前提下，按显式声明暴露宿主 `127.0.0.1:<port>` 推理/HTTP/TCP 服务，支持并发、RPS、字节上限、超时控制与活体撤权；通道采用 `"CBIO"` 流式帧（`48 KiB`）及可选 `"CSHM"` `ShmStore` 二进制帧（`192 KiB`，无 Base64 膨胀）。客体端配套 `/usr/local/bin/chrix-compute`。[HostComputeBridge.cs](https://github.com/iron-water/Chrix/blob/main/product/HostComputeBridge.cs)

```powershell
.\chrix.exe start work jit --compute-bridge llm=http://127.0.0.1:11434/v1 --compute-max-concurrency 4
.\chrix.exe compute status work
.\chrix.exe revoke work compute
```

### 可复现环境胶囊（`chrix.capsule/v1`）

将架构、内核/initrd SHA-256、HTTP Range 分块 rootfs 索引、确定性启动命令/环境变量与可选工作区 Merkle 根打包为几 KB 的 JSON 清单（附规范化 `capsuleDigest`）。命中 `%CHRIX_HOME%\.range-cache-v1\` 缓存后可完全离线重放并在首次读取时逐块重算 SHA-256 防盘面篡改。[`Capsule.cs`](https://github.com/iron-water/Chrix/blob/main/product/Capsule.cs)

```powershell
.\chrix.exe capsule export --out demo.capsule.json --name demo --rootfs .\rootfs.erofs --cmd /usr/bin/id
.\chrix.exe capsule verify demo.capsule.json
.\chrix.exe capsule run demo.capsule.json --json
```

### 发行版、服务、存储与运维工具

- `chrix distro list | add | index | add-range | range-status | range-read`
- `chrix service NAME define|list|start|status|restart|stop|logs|remove`
- `chrix pkg NAME install-local TRUSTED.deb|SIGNED.apk`
- `chrix storage status NAME | grow NAME --size 2G [--finish]`
- `chrix mount NAME [--backend auto|projfs|cloudfiles] | unmount NAME | workspace NAME`
- `chrix host-info | setup-admin | admin-cache | admin-net inspect | etw status|capture|analyze`
