# Getting Started

[简体中文](https://github.com/iron-water/Chrix/wiki/Getting-Started-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · CLI, SDKs and MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK)

This guide targets Windows 11 x64 and a locally prepared Ubuntu amd64 runtime package. Run commands as a **standard (non-elevated) user** in PowerShell 7. Verify the runtime directory contains `chrix.exe`, `worker/`, `x64/chrix-kernel.dll`, and `assets/amd64/manifest.json` with all referenced image files. Framework-dependent development builds also require the Windows x64 .NET 11 runtime. See [Build and Test](https://github.com/iron-water/Chrix/wiki/Build-and-Test) to assemble a runtime from source.

## Check the runtime

```powershell
.\chrix.exe --help
.\chrix.exe host-info
```

Key environment variables (use consistent values across all terminals talking to the same environment):

| Variable | Purpose |
| --- | --- |
| `CHRIX_HOME` | Directory storing named environments, overlays, and checkpoints. |
| `CHRIX_ASSETS` | Explicit path to an `assets/<arch>/manifest.json` file. |
| `CHRIX_RUNTIME` | Explicit path to a matching `worker/` directory. |
| `CHRIX_PIPE` | Explicit bare local named pipe override for `chrixd` (bypasses the `CHRIX_HOME` suffix rule). |

## Boot an offline Ubuntu environment

Create a `restricted --offline` environment (no host directory share, no network adapter, no port forwards) and start it in JIT mode. Keep the first terminal open while foreground `start` runs:

```powershell
.\chrix.exe create wiki-demo restricted --arch amd64 --offline --cpus 1 --ram 1536
.\chrix.exe start wiki-demo jit
```

In a second PowerShell window in the same runtime directory:

```powershell
.\chrix.exe run wiki-demo -- /usr/bin/uname -m
.\chrix.exe exec wiki-demo 'readlink /proc/1/exe'
.\chrix.exe stop wiki-demo
```

The first command outputs `x86_64`; on standard amd64 packages, the second outputs `/usr/local/lib/chrix/init` (the default PID 1). `shell wiki-demo` opens an interactive guest PTY (`mio@NaiLoong` on standard Ubuntu images). Add `--init systemd` when booting a compatible full Ubuntu image that requires systemd:

```powershell
.\chrix.exe start wiki-demo jit --init systemd
```

## Start the single-owner daemon (`chrixd`)

All SDKs, `Chrix.Desktop`, and FuFuCode `ext/chrix/` talk to `chrixd` over a `CurrentUserOnly` named pipe (`chrix-<SID>`, with a 16-hex SHA-256 suffix when `CHRIX_HOME` is set):

```powershell
.\chrix.exe daemon --idle-seconds 120
# Or keep it running until explicitly stopped:
.\chrix.exe daemon --resident
```

`chrix daemon` refuses elevated sessions. Optional flags `--pipe NAME`, `--docker-engine NAME`, and `--docker-isolated CONFIG` bind isolated test pipes or enable the two independent Docker endpoints (see [Docker and Containers](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers)).

## Use Windows Terminal with `tools/chrix-terminal.ps1`

The repository ships [`tools/chrix-terminal.ps1`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-terminal.ps1) as a thin launcher over existing Chrix defaults (`4 vCPU`, `1024 MiB`, `jit`, `--net-fast`, `--disk-cache durable`, `--detach-key none`, raw VT ConPTY passthrough):

```powershell
# Inspect the launch plan without booting
pwsh -NoProfile -File tools/chrix-terminal.ps1 -PrintPlan

# Install/update a Windows Terminal profile (backs up settings.json.bak first)
pwsh -NoProfile -File tools/chrix-terminal.ps1 -InstallProfile

# Open with an explicit writable project folder and host loopback proxy
pwsh -NoProfile -File tools/chrix-terminal.ps1 -ShareRw C:\Projects\MyApp -UseHostProxy
```

The launcher enforces fail-closed rules: it refuses drive roots (`C:\`), wildcard forwards (`0.0.0.0`), and un-opted non-loopback forwards. Pass `-PassEnv VAR` to forward specific host variables (no host environment dump), `-EgressPolicy FILE` for [blind credential injection](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK#secret-injecting-egress-proxy), or `-ComputeBridge` for local inference endpoints. When present on the host, it can also perform redacted Magpie gateway sync (`-NoMagpieSync` to disable) and incremental FuFuCode `linux-x64` FUI sync from `C:\CustomPrograms\FuFuCode\fui-linux\` (`-NoFuiSync` or `-FuiLinuxRoot` / `CHRIX_FUI_LINUX_ROOT` to override).

## Try live mode

With `wiki-demo` stopped, start it in live mode with `--detach` (runs in the background and returns once the guest agent responds):

```powershell
.\chrix.exe live start wiki-demo --detach
.\chrix.exe live status wiki-demo
.\chrix.exe live exec wiki-demo --id hello --cwd / -- /bin/echo ready
.\chrix.exe stop wiki-demo
```

Continue to [Live Machine](https://github.com/iron-water/Chrix/wiki/Live-Machine) for checkpoint, fork, restore, shares, ports, and cancellation.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `--help` works, `create` cannot find images | Check `assets/<arch>/manifest.json` and referenced files; `CHRIX_ASSETS` must point to the manifest file itself. |
| Kernel or shim fails to load | Use matched artifacts from one build (`x64/chrix-kernel.dll` for amd64, `worker/chrix-kernel.dll` for ARM64; both are Windows x64 PE DLLs). |
| `chrixd` refuses to start | `chrix daemon` requires a non-elevated user session. |
| Environment is busy | Stop the running instance (`chrix stop NAME`) before changing mode or stopped-only config. |
| Large RAM request rejected | Run `chrix host-info` and compare host admission limits and available commit against `--ram`. |
| Second terminal cannot see environment | Confirm matching Windows account, `CHRIX_HOME`, `CHRIX_PIPE`, runtime, and assets. |
