# Live Machine

[简体中文](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · FuFuCode](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration)

W5 preserves Linux process state so a running amd64 environment can be checkpointed and resumed in a new Windows Worker. The source resumes after capture. A fork or restore starts a distinct guest instance with an independent writable overlay. Use the same Windows user, Chrix home and compatible amd64 runtime and assets for the checkpoint and its restore. [Live control implementation](https://github.com/iron-water/Chrix/blob/main/product/LiveCli.cs) · [Branch implementation](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Branching.cs#L1063-L1126)

## Start and branch

Use a `restricted --offline` amd64 environment with a fresh name. Live startup rejects host directory shares, port forwards, configured egress policy, guest-to-host commands, shared-memory grants and compute bridges. Save the desired RAM and CPU count when creating or configuring the environment. `live start ENV` runs in the foreground. Use a second terminal for lifecycle commands. `live start ENV --detach` starts the broker in the background and returns to PowerShell once the guest responds. [Live eligibility](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L111-L136) · [Foreground and detached startup](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/LiveCli.cs#L55-L112)

**Cleanup in this example**. Each `live drop` deletes the named child and its changes. The parent environment and named checkpoint remain.

```powershell
.\chrix.exe create wiki-live restricted --arch amd64 --offline --cpus 2 --ram 512
.\chrix.exe live start wiki-live --detach
.\chrix.exe live status wiki-live
.\chrix.exe live exec wiki-live --id mark --cwd / -- /bin/sh -c 'printf ready > /dev/shm/wiki-marker'
.\chrix.exe live checkpoint wiki-live baseline
.\chrix.exe live checkpoints wiki-live
.\chrix.exe live fork wiki-live wiki-task-a
.\chrix.exe live exec wiki-task-a --id verify-a --cwd / -- /bin/cat /dev/shm/wiki-marker
.\chrix.exe live drop wiki-task-a
.\chrix.exe stop wiki-live
.\chrix.exe live restore wiki-live baseline wiki-task-b
.\chrix.exe live exec wiki-task-b --id verify-b --cwd / -- /bin/cat /dev/shm/wiki-marker
.\chrix.exe live drop wiki-task-b
```

Both `cat` commands should print `ready`. The marker resides in guest tmpfs, so its presence tests memory recovery. `checkpoint ENV LABEL` publishes an immutable named checkpoint while keeping the source running. `live fork ENV CHILD [NEW-LABEL]` captures the running source's current state and starts the child. The optional label names the new checkpoint for later reuse. If you omit the label, Chrix attempts to remove the temporary checkpoint after the fork. Use `live restore ENV LABEL CHILD` to start a child from an existing checkpoint, including when the source is stopped. `drop CHILD` stops and removes a live branch and its writable state. Keep the source environment and its named checkpoint for later restores. [Live branch methods](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Branching.cs#L1063-L1126) · [End-to-end test](https://github.com/iron-water/Chrix/blob/main/tests/live/live_machine_test.py)

`live status` reports fields including `running`, `processState`, `restored`, `backend` and, for a running guest, `workerPid`. Look for `processState: true` on the result of `fork` or `restore` and `restored: true` on the child's status to confirm that it resumed a checkpoint. `processState` in a running source's status also indicates that live state is available there. [Status fields](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/HotMachineStore.cs#L114-L124) · [Restore result](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Branching.cs#L1113-L1117)

## Run and cancel a guest command

`live exec` accepts a unique caller-supplied `--id` (1–64 ASCII letters, digits, dots, underscores or hyphens, starting with a letter or digit), an optional absolute guest `--cwd` (default `/`) and an absolute guest program followed by its literal arguments after `--`. Call `/bin/sh -c` explicitly when you want Linux shell interpretation. Stdout and stderr come back on separate streams, and a completed program returns its guest exit code. The deadline is 1–120 seconds with 120 seconds as the default. Use `--stdin` to pass up to 48 KiB, then close input to let the command begin. [Live command parser and transport](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/LiveCommand.cs#L19-L119)

Start the source again and launch a long command in the first terminal. Issue the cancel command from a second terminal under the same Windows user while `sleep` is running.

```powershell
.\chrix.exe live start wiki-live --detach
.\chrix.exe live exec wiki-live --id example-sleep -- /bin/sleep 60
```

```powershell
.\chrix.exe live cancel wiki-live --id example-sleep
```

The cancel channel is bound to the current user, environment instance and execution ID. The guest agent terminates the command's process group. The interrupted exec reports cancellation and exits `130`. A cancel request that cannot find or contact the active execution returns an error. Run `.\chrix.exe stop wiki-live` when finished. [Cancellation implementation](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/LiveCommand.cs#L94-L159)

## What resumes

| At the checkpoint | At restore |
| --- | --- |
| Guest RAM, vCPU boundary state and writable Linux kernel state at `KW_PARK` | The new Worker maps validated copy-on-write sections and resumes Linux tasks. Guest PIDs and RAM-backed data can survive. |
| Quiesced device state, queue indexes and the writable disk bank | Devices are checked and rebound, and the child starts with its own writable disk. |
| Root, initramfs, kernel and shim identities, CPU count, RAM size and digests | The broker checks a matching runtime and topology, bank lengths and SHA-256 digests, and the Windows-user-bound metadata seal. |
| Guest network state | Established TCP streams reset on the child. Supported guest listening sockets can accept fresh connections. The child's boot ID and random state are renewed. |
| Host resources | The new Worker creates its own Fibers, handles, IPC and process-local translation state. Old host grants are excluded. |

The broker coordinates all vCPUs and active DMA before publication, writes the snapshot to a staged directory, and publishes all banks with a final rename. Invalid or incompatible state fails restore. Checkpoint banks can contain secrets from memory and disk. See [Security and Limitations](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations#checkpoint-data). [Checkpoint and restore code](https://github.com/iron-water/Chrix/blob/main/product/HotMachineStore.cs) · [Snapshot format](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/HotState.cs)

## Cold disk workflow and local evidence

The ordinary `snapshot`/`restore` commands and `branch checkpoint`/`branch rollback` preserve the stopped guest's disk. Use those commands when a reboot is acceptable or for an ARM64 guest. Native amd64 live state and Wasm snapshots are backend-specific. Cross-machine migration and ARM64 live restore remain outside this baseline. [Cold branch implementation](https://github.com/iron-water/Chrix/blob/main/product/Branching.cs) · [Browser snapshot contract](https://github.com/iron-water/Chrix/blob/main/sdk/browser/README.md)

Local runs exercised parent continuity, parent and child writes to the same path, tmpfs and running-task recovery, a second restore, cancellation, and rejection of a damaged checkpoint bank. In the busy two-vCPU, 512 MiB run, parent and child completed the calculation, the child renewed entropy, and the tested guest loopback listener accepted a new connection after the old TCP stream reset. Those are results for the tested image and host. [Lifecycle test](https://github.com/iron-water/Chrix/blob/main/tests/live/live_machine_test.py) · [Busy-fork test](https://github.com/iron-water/Chrix/blob/main/tests/live/busy_fork.py)
