# FuFuCode Integration

[简体中文](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · Architecture](https://github.com/iron-water/Chrix/wiki/Architecture)

Chrix ships opt-in adapter source for a separate FuFuCode checkout. The integration builds on the public FuFuCode workspace and shell contracts and uses the Chrix CLI to operate an amd64 guest. A compatible FuFuCode host build, prepared Chrix runtime, working guest workspace mount and guest Git are prerequisites for the workspace flow. [Host adapter](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/README.md) · [Workspace adapter](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/README.md)

| Adapter | Responsibility |
| --- | --- |
| **Workspace** | Registers the `chrix` fork provider. Creates and reuses an installed guest baseline, restores per-task views, and provides history and guest-side `GitCandidate` APIs. [Workspace source](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode/ChrixWorkspaceForkProvider.cs) |
| **Shell** | Implements `ISandboxExecutionService` and `ICommandProcess` over `chrix live exec` and `chrix live cancel`. It keeps the two output streams separate and relays the guest command's result. [Shell contract](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Shell/README.md) |
| **Host** | Supplies source and registration templates for the FuFuCode host. A per-call provider sends `run_command` to the guest for a Chrix-managed workspace view. [Host registration](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/Chrix.FuFuCode.Host/ChrixHostIntegration.cs) |

## Apply the host adapter

From the Chrix source root, set `$fuFuRoot` to a compatible FuFuCode worktree. `status` and `apply --dry-run` check whether the exact source anchors match. `apply` copies the adapters and inserts five marked template blocks into the FuFuCode worktree. A missing or ambiguous anchor stops the script so the host can be checked against the adapter contract. [Application script](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/apply_fufucode.py)

```powershell
$fuFuRoot = 'C:\src\FuFuCode'
python -B -u integrations/FuFuCode/Host/apply_fufucode.py status --fufucode $fuFuRoot
python -B -u integrations/FuFuCode/Host/apply_fufucode.py apply --dry-run --fufucode $fuFuRoot
```

Review the dry-run output and save any unrelated edits first. The next two commands **modify and build the separate FuFuCode checkout**.

```powershell
python -B -u integrations/FuFuCode/Host/apply_fufucode.py apply --fufucode $fuFuRoot
dotnet build (Join-Path $fuFuRoot 'src/FuFuCode.Daemon/FuFuCode.Daemon.csproj') -c Release
```

Use `python -B -u integrations/FuFuCode/Host/apply_fufucode.py revert --fufucode $fuFuRoot` to undo the adapter source and template insertions owned by the script. [Apply and revert contract](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/integrations/FuFuCode/Host/README.md?plain=1#L88-L102)

## Enable and select the provider

Set the environment in the process that launches the integrated FuFuCode host. The integration is off by default. `CHRIX_EXE` can point to `chrix.exe` or `chrix.dll` and defaults to `chrix` on `PATH`. `CHRIX_HOME` is passed to Chrix to select its data directory. [Workspace options](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/integrations/FuFuCode/Workspace/Chrix.FuFuCode/ChrixWorkspaceOptions.cs#L12-L54)

```powershell
$env:FUFUCODE_CHRIX = '1'
$env:CHRIX_EXE = 'C:\chrix-runtime\chrix.exe'
$env:CHRIX_HOME = 'C:\chrix-data\fufucode'
```

In the project's `.fumo/workspace.json`, set `provider` to `chrix`. Keep any other workspace settings the project uses. Then create and open a FuFuCode workspace view through that provider. Opening the Windows checkout directory directly keeps the ordinary FuFuCode command route. A session rooted at the registered Chrix view or a subdirectory uses the guest route. [Host selection and workspace configuration](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/README.md)

```json
{
  "provider": "chrix"
}
```

## Workspace and command behavior

1. The Workspace adapter keys the baseline by repository, commit, dependency configuration, install commands and guest paths. On a miss, it starts an amd64 guest with `live start ENV --detach`, transfers a Git bundle, checks out the requested commit, runs the configured install commands, checkpoints the environment, and stops it. The guest uses its own checkout and disk. Dependency installs must be satisfiable by the configured guest and policy. [Baseline implementation](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode/ChrixBaselines.cs)
2. A task view restores the baseline checkpoint into its own live child and mounts the guest workspace at the host view path. `FUFUCODE_CHRIX_GUEST_ROOT` takes precedence over the guest root returned by Chrix, with `/root/workspace` as the final default. [View lifecycle](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode/ChrixWorkspaceForkProvider.cs) · [Guest root precedence](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/integrations/FuFuCode/Workspace/Chrix.FuFuCode/ChrixWorkspaceOptions.cs#L38-L54)
3. For `run_command`, the host maps the view root and its subdirectories to the guest workspace. FuFuCode command text is one argument to a guest shell's `-c` option. The default is `/bin/sh`, or the absolute guest shell in `FUFUCODE_CHRIX_GUEST_SHELL`. Explicit `sh` or `bash` selects that Linux program. A Windows shell name, missing binding or unmapped cwd is an error for a Chrix view and never triggers Windows execution. [Guest command routing](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/Chrix.FuFuCode.Host/ChrixGuestCommandProvider.cs)
4. FuFuCode cancellation calls `live cancel` with the active execution ID. The guest agent terminates the process group. The adapter reports a failed or unconfirmed cancellation as an error. The guest CLI imposes a per-command limit of 120 seconds, up to 64 arguments of 4,095 UTF-8 bytes each, and a 12 KiB argument-metadata budget. The Shell adapter supplies empty stdin and uses the guest command environment. [Shell behavior and limits](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Shell/README.md) · [Guest argument bounds](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/GuestProgram.cs#L11-L20)

The Workspace API supports checkpoint and restore through `ChrixWorkspaceHistory`. It can build a `GitCandidate` in the guest through `ChrixWorkspaceView`, with the base commit, binary patch and changed-file list. These APIs are available to callers that wire them in. The supplied host templates connect workspace fork registration and command routing. Default host timeline and publish integration remains open. [Workspace API](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/README.md) · [Host integration limitations](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/README.md)

## Build and verify the adapters

Set `FuFuCodeRoot` for MSBuild and the test runners if the host checkout is outside the default sibling directory. The Shell and Host test runners use fake Chrix CLI fixtures. The Workspace test project also provides a `--live` workflow with real mounts and guest commands, given compatible local runtime and asset inputs. [Workspace test project](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode.Tests/Chrix.FuFuCode.Tests.csproj) · [Real workspace workflow](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode.Tests/RealWorkflow.cs)

```powershell
$env:FuFuCodeRoot = $fuFuRoot
$workspaceTests = 'integrations/FuFuCode/Workspace/Chrix.FuFuCode.Tests/Chrix.FuFuCode.Tests.csproj'
dotnet build $workspaceTests -c Release
dotnet run --project $workspaceTests -c Release --no-build
dotnet build integrations/FuFuCode/Host/Chrix.FuFuCode.Host/Chrix.FuFuCode.Host.csproj -c Release
python -B -u integrations/FuFuCode/Shell/tests/run_tests.py
python -B -u integrations/FuFuCode/Host/tests/run_tests.py
```

To run the real Workspace workflow, point `CHRIX_EXE` to the prepared native runtime, use a dedicated `CHRIX_HOME` and use `dotnet run --project $workspaceTests -c Release --no-build -- --live` after the build. The local checks record 23 Workspace, 18 Shell and five Host cases. Workspace validation included a real two-task flow using the shared baseline, mounted views, checkpoint, restore and guest-side candidate generation. The host templates were also built in a compatible FuFuCode worktree. The full FuFuCode-host-to-real-guest `run_command` flow still needs end-to-end verification. [Workspace test workflow](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Workspace/Chrix.FuFuCode.Tests/RealWorkflow.cs) · [Host test scope](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/README.md)
