# CLI, SDKs and MCP

[简体中文](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix) · [Next · Live machines](https://github.com/iron-water/Chrix/wiki/Live-Machine)

The examples connect to **one running Windows-backed environment**. They all run `/usr/bin/sort` with two input lines. The guest writes `alpha` followed by `beta`, returns exit code `0` and leaves stderr empty. Use an Ubuntu image that contains `/usr/bin/sort`. For portable Wasm, follow the separate [browser](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md) or [Node](https://github.com/iron-water/Chrix/blob/main/sdk/js/README.md) guide.

## Prepare one environment

Use PowerShell 7 as a standard Windows user. Set three variables in the current session, replacing the paths and the placeholder with values from your build. `CHRIX_BUNDLE` must contain an inventory for the SDK examples. Obtain the expected inventory SHA-256 separately from the trusted builder. `CHRIX_HOME` must be a writable directory **outside** the bundle. The CLI and SDK need to use the same home and username. See [bundle inputs](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md) and the [Python adapter](https://github.com/iron-water/Chrix/blob/main/sdk/python/chrix.py).

```powershell
$env:CHRIX_BUNDLE = 'C:\chrix\bundle'
$env:CHRIX_HOME = 'C:\chrix\sdk-home'
$env:CHRIX_BUNDLE_PIN = '<inventory SHA-256 from the builder>'
$cli = Join-Path $env:CHRIX_BUNDLE 'chrix.exe'
& $cli list
```

For a **new** name and a bundle with amd64 assets, run the next two commands. If `sdk-demo` is already running, skip creation and startup. The CLI examples also work with an unpacked development runtime.

```powershell
& $cli create sdk-demo restricted --arch amd64 --offline
& $cli live start sdk-demo --detach
```

## PowerShell

```powershell
"beta`nalpha" | & $cli run sdk-demo --stdin -- /usr/bin/sort
$LASTEXITCODE
```

The PowerShell pipeline above handles text. Use the SDK examples below for exact bytes. The separator `--` ends Chrix option parsing. A program path and `--cwd` refer to absolute Linux paths. `run` sends literal arguments. For pipes, expansion or redirection in a trusted script, pass `/bin/sh -c` explicitly or use `exec ENV 'command'`. Keep untrusted values in separate arguments.

To cancel a long command, run the first line in one terminal and the second in another with the same user, home and `$cli` path. Cancel before the sleep finishes.

```powershell
& $cli live exec sdk-demo --id wait-1 --timeout 90 -- /bin/sleep 60
& $cli live cancel sdk-demo --id wait-1
```

`live cancel` returning `0` means the cancellation request reached the local pipe. An absent or unavailable request returns `2`. An interrupted `live exec` can exit with `130`. Choose a different ID for concurrent calls. IDs have 1–64 ASCII characters, start with a letter or digit and may then contain letters, digits, dots, underscores and hyphens. [Cancellation implementation](https://github.com/iron-water/Chrix/blob/main/product/LiveCommand.cs)

## Python 3.11+

From the source root, set `$env:PYTHONPATH = (Resolve-Path sdk/python).Path`. Run this code under Python in the same session. `connect` closes the MCP channel on exit and leaves the broker running. [Python usage and ownership](https://github.com/iron-water/Chrix/blob/main/sdk/python/README.md)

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

## Node.js 22+

Save this as an `.mjs` file in the source root for the relative import. `session.run` accepts a `Buffer` and an optional `AbortSignal`. Close the session even on failure. [JavaScript implementation](https://github.com/iron-water/Chrix/blob/main/sdk/js/chrix.mjs)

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

## MCP over stdio

Configure the client to launch the absolute `chrix.exe` path with arguments `["mcp", "sdk-demo"]` and the same `CHRIX_HOME`. Use `tools/list` after initialization to inspect the instance-bound tools. The following JSON is the `params` object for `tools/call`. [Server dispatch](https://github.com/iron-water/Chrix/blob/main/product/Mcp.cs)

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

Check transport errors first, then decode the tool result. `guest_run` reports `exit`, `stdoutBase64` and `stderrBase64`. For `guest_branch`, the live actions are `hotcheckpoint` with `label`, `hotfork` with `branch` and an optional fresh `label`, `hotrestore` with `label` and `target`, and `hotsnapshots` for listing. The plain `checkpoint` action belongs to the stopped-disk workflow.

## Limits and cleanup

| Input | Limit for a native structured command |
| --- | --- |
| Arguments after the program | 64, up to 4095 UTF-8 bytes each, no NUL bytes |
| Encoded argument metadata | 12 KiB including the working directory and length fields |
| Standard input | 48 KiB per request |
| Timeout | 1–120 seconds |
| Larger files | Use `upload` and `download` with new destinations. Single-file MCP reads and creates are limited to 64 KiB. |

See [GuestProgram.cs](https://github.com/iron-water/Chrix/blob/main/product/GuestProgram.cs) for the exact limits. A failed inventory check calls for comparing the trusted digest and package. A missing instance usually means the clients are using different homes. If you started this environment, stop it when finished. The disk remains available for a later start.

```powershell
& $cli stop sdk-demo
```
