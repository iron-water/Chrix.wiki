# Getting Started

[简体中文](https://github.com/iron-water/Chrix/wiki/Getting-Started-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · CLI, SDKs and MCP](https://github.com/iron-water/Chrix/wiki/CLI-and-SDK)

This walkthrough targets Windows 11 x64 and a trusted, locally prepared Ubuntu amd64 runtime. Start with a regular user account and PowerShell. The runtime needs the Windows x64 launcher and broker, the matching `worker/` and `x64/` directories, and prepared `assets/amd64/` files. Keep the package layout intact. Framework-dependent development builds also require a Windows x64 .NET 11 runtime. A source checkout can build the CLI and display help before you have any guest assets. See [Build and Test](https://github.com/iron-water/Chrix/wiki/Build-and-Test) for inputs and assembly.

## Check the runtime

From the prepared runtime directory, run the following commands.

```powershell
.\chrix.exe --help
.\chrix.exe host-info
```

The default amd64 manifest is `assets/amd64/manifest.json`. It names the initramfs, root image and blank writable overlay and records their SHA-256 digests. `CHRIX_ASSETS` can point to another matching manifest file, and `CHRIX_RUNTIME` can point to another matching Worker directory. Use those overrides only when your artifacts are intentionally in a different layout. `CHRIX_HOME` selects where named environments and their writable disks are stored. Use the same values in each terminal that works with an environment. [CLI options](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Program.cs#L7-L47) · [Manifest and environment handling](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L23-L45)

## Boot an offline Ubuntu environment

Choose a fresh environment name. `create` prepares its writable disk and stores its CPU and memory settings. The `restricted --offline` example uses local image assets and starts without host directory shares, a guest network adapter or port forwards. [Environment creation](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L59-L75)

In the first PowerShell window, run the following from the runtime directory. Keep the window open while the foreground `start` command runs.

```powershell
.\chrix.exe create wiki-demo restricted --arch amd64 --offline --cpus 1 --ram 1536
.\chrix.exe start wiki-demo jit
```

After Ubuntu finishes booting, use a second PowerShell window in the same runtime directory. The first command prints `x86_64`. On a standard amd64 development package, the second prints `/usr/local/lib/chrix/init`, the default guest PID 1. [AMD64 boot options](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L118-L136) · [Guest init selection](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/native/x64/ubuntu-boot.c#L316-L319)

```powershell
.\chrix.exe run wiki-demo -- /usr/bin/uname -m
.\chrix.exe exec wiki-demo 'readlink /proc/1/exe'
.\chrix.exe stop wiki-demo
```

`run` accepts an absolute Linux program path and individual arguments after `--`. `exec` takes guest command text. `shell wiki-demo` attaches an interactive guest terminal while the environment is running. `stop` shuts down the guest and leaves the named environment and its writable disk available for a later start. [Command dispatch](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Program.cs#L126-L132) · [Stop command](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Program.cs#L217-L219)

## Boot Ubuntu with systemd

With `wiki-demo` stopped and a systemd-capable Ubuntu asset set, run this command in the first window to select systemd explicitly.

```powershell
.\chrix.exe start wiki-demo jit --init systemd
```

In the second window, run `.\chrix.exe exec wiki-demo 'readlink /proc/1/exe'` again. It should print `/usr/lib/systemd/systemd`. Run `.\chrix.exe stop wiki-demo` before moving on. [Systemd acceptance test](https://github.com/iron-water/Chrix/blob/main/tests/software/native-systemd.py)

## Try live mode

With `wiki-demo` stopped, start it in live mode. `live start ENV` runs in the foreground. With `--detach`, the broker runs in the background and the command returns after the guest answers a readiness probe, so you can run all three commands in the same window.

```powershell
.\chrix.exe live start wiki-demo --detach
.\chrix.exe live status wiki-demo
.\chrix.exe live exec wiki-demo --id hello --cwd / -- /bin/echo ready
```

The command prints `ready` on stdout. Run `.\chrix.exe stop wiki-demo` when done. [Live Machine](https://github.com/iron-water/Chrix/wiki/Live-Machine) uses a separate name for the checkpoint walkthrough. Live mode uses the CPU and memory settings stored when you created the environment. [Live startup](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/LiveCli.cs#L55-L112) · [Resource defaults](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L125-L128)

## Diagnose a startup problem

| Symptom | What to check |
| --- | --- |
| The CLI displays help, but `create` cannot resolve an image | Check the `amd64` manifest and its referenced files. `CHRIX_ASSETS` must point to the manifest itself. |
| A kernel or shim fails to load | Use a matched runtime from one build. Both native kernel DLLs are Windows x64 binaries, and the amd64 guest needs the kernel in the `x64/` slot. |
| An environment is busy | The environment has an active broker or a held lease. Use `list` and `live status` to inspect it. Stop the running environment before starting it in another mode. |
| A large RAM request is rejected | Check `host-info` for host admission limits and reduce `--ram` or close other instances. The guest RAM ceiling is separate from available Windows memory and commit. |
| A second terminal finds a different environment or no environment | Check that both terminals use the same `CHRIX_HOME`, compatible runtime and assets, and Windows account. |

[Admission checks](https://github.com/iron-water/Chrix/blob/main/product/Admission.cs) · [Environment records and leases](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L23-L45)
