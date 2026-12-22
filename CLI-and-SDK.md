# CLI, SDKs and MCP

[简体中文](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · Live machines](https://github.com/iron-water/Chrix/wiki/Live-Machine)

Chrix exposes a single per-user daemon (`chrixd`) speaking [Machine API v1](https://github.com/iron-water/Chrix/blob/main/api/machine-v1/README.md) (`openrpc.json`, **76 methods, 216 schemas, 1 notification** `events.item`). The CLI, MCP server, `.NET 11`, Python, and Node.js SDKs, `Chrix.Desktop`, and the FuFuCode extension all connect to this single owner over a Windows `CurrentUserOnly` byte-mode named pipe.

## Machine API v1 transport & concurrency

- **Pipe naming** (identical across `chrixd` and every SDK): explicit `--pipe` / `pipeName` wins; otherwise `CHRIX_PIPE` verbatim; otherwise `chrix-<SID>`, appending `-<first 16 hex of SHA-256(UTF8(UPPER(canonicalRootWithoutTrailingSlash)))>` when `CHRIX_HOME` is set.
- **Framing**: 4-byte unsigned little-endian length prefix (`1..262144` bytes) + strict UTF-8 JSON-RPC 2.0 object (by-name `params`, no batch arrays).
- **Handshake**: first frame must be `initialize {major:1}` → `{major:1, capabilities:[...]}`. Capabilities are bound to the connection; clients degrade cleanly rather than optimistically invoking unsupported methods (`-32003`).
- **Optimistic concurrency**: every `Machine` carries a non-zero 32-hex `instanceId` (stable across stop/start, rotated on delete+recreate/fork/restore). Instance-bound calls accept `expectedId` and fail atomically with `-32005` on mismatch.
- **Single-use raw pipes**: `stream.open({direction:"upload"|"download"})` returns `{streamId, pipeName}` for arbitrary-size binary I/O (`exec.*`, `pty.*`, `fs.read/write`, `shm.read/write`, `guest.fetch`) with no JSON Base64 framing limit. Connect the pipe *before* dispatching the RPC; client EOF ends uploads and server EOF ends downloads.

Start the daemon with `.\chrix.exe daemon --idle-seconds 120` (or `--resident`) before connecting SDK clients.

## .NET 11 SDK (`Chrix.Sdk`)

Zero-dependency `net11.0` library (`sdk/dotnet/Chrix.Sdk.csproj`, `AllowUnsafeBlocks=false`) with full local capability gating derived from `openrpc.json`, duplex concurrent calls, cancellation, and raw stream helpers. [`.NET SDK docs`](https://github.com/iron-water/Chrix/blob/main/sdk/dotnet/README.md)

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

Zero-dependency stdlib client (`sdk/python/chrix.py`) speaking Machine API v1 directly (never spawns `chrix.exe`), plus a compatibility `Runtime` / `Environment` layer backed by `MachineClient`. [`Python SDK docs`](https://github.com/iron-water/Chrix/blob/main/sdk/python/README.md)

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

## Node.js 22+ & Browser Wasm SDKs

Zero-dependency `sdk/js/chrix.mjs` provides `MachineClient` (native Windows pipe) and the separate `PortableMachine` Wasm backend (`sdk/js/portable.mjs`). The browser SDK (`sdk/browser/`) runs an ARM64 Wasm kernel backed by OPFS and answers `initialize({major:1})` with the Wasm capability subset (`arch.arm64`, `wasm.run`, `wasm.files`, `wasm.snapshot`, `wasm.guestHttp`, `wasm.browser`, `wasm.console`). [`Node SDK docs`](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md) · [`Browser SDK docs`](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md)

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

## MCP over stdio

Configure an MCP client to launch `chrix.exe` with `["mcp", "sdk-demo"]` and matching `CHRIX_HOME` (or `["mcp"]` without a machine name to list environments). Use `tools/list` to inspect bound tools such as `guest_run`, `guest_session`, `guest_fetch`, and `guest_branch` (cold `checkpoint`/`rollback` and live `hotcheckpoint`/`hotfork`/`hotrestore`/`hotsnapshots`). [`product/Mcp.cs`](https://github.com/iron-water/Chrix/blob/main/product/Mcp.cs)

## Additional CLI capabilities

### Secret-injecting egress proxy

Keep API tokens out of guest memory, `/proc/*/environ`, Worker processes, and overlay disks. [`SecretVault.cs`](https://github.com/iron-water/Chrix/blob/main/product/SecretVault.cs) stores secrets encrypted with Windows DPAPI (CurrentUser scope, explicit ACL) under `%CHRIX_HOME%\.secrets\vault.json`, and [`SecretEgressProxy.cs`](https://github.com/iron-water/Chrix/blob/main/product/SecretEgressProxy.cs) selectively injects credentials on matched HTTPS targets inside the Broker (`strict` default fail-closed or `inject-only`; non-secret allowlisted hosts pass through as blind TCP tunnels; redirects never leak credentials).

```powershell
.\chrix.exe secret set OPENAI_KEY --from-env OPENAI_API_KEY
.\chrix.exe start work jit --egress-policy .\policy.json --egress-mode strict --egress-block-direct
.\chrix.exe egress status work
.\chrix.exe revoke work egress
```

### Local compute bridge (`vsock 2:4043` + `ShmStore 2:4042`)

Explicitly expose loopback (`127.0.0.1:<port>`) host inference/HTTP/TCP services to the guest with zero GPU/NPU driver passthrough, concurrency/RPS/byte/timeout caps, and live revocation. Uses `"CBIO"` streaming frames (`48 KiB`) and optional `"CSHM"` binary `ShmStore` frames (`192 KiB`, zero Base64 bloat). Guest helper: `/usr/local/bin/chrix-compute`. [`HostComputeBridge.cs`](https://github.com/iron-water/Chrix/blob/main/product/HostComputeBridge.cs)

```powershell
.\chrix.exe start work jit --compute-bridge llm=http://127.0.0.1:11434/v1 --compute-max-concurrency 4
.\chrix.exe compute status work
.\chrix.exe revoke work compute
```

### Reproducible environment capsules (`chrix.capsule/v1`)

Lock architecture, kernel/initrd SHA-256, chunked HTTP Range rootfs index, deterministic command/env, and optional workspace Merkle root into a compact JSON manifest with canonical `capsuleDigest`. Cache hits under `%CHRIX_HOME%\.range-cache-v1\` run fully offline with per-chunk SHA-256 re-verification. [`Capsule.cs`](https://github.com/iron-water/Chrix/blob/main/product/Capsule.cs)

```powershell
.\chrix.exe capsule export --out demo.capsule.json --name demo --rootfs .\rootfs.erofs --cmd /usr/bin/id
.\chrix.exe capsule verify demo.capsule.json
.\chrix.exe capsule run demo.capsule.json --json
```

### Distributions, services, storage & admin tools

- `chrix distro list | add | index | add-range | range-status | range-read`
- `chrix service NAME define|list|start|status|restart|stop|logs|remove`
- `chrix pkg NAME install-local TRUSTED.deb|SIGNED.apk`
- `chrix storage status NAME | grow NAME --size 2G [--finish]`
- `chrix mount NAME [--backend auto|projfs|cloudfiles] | unmount NAME | workspace NAME`
- `chrix host-info | setup-admin | admin-cache | admin-net inspect | etw status|capture|analyze`
