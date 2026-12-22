# Live Machine

[简体中文](https://github.com/iron-water/Chrix/wiki/Live-Machine-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · Docker and containers](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers)

Chrix live mode preserves guest RAM, writable Linux kernel state (`KW_PARK`), and quiesced device state so a running environment can be checkpointed, forked, and restored in a fresh Windows Worker. With P1 and P8 (`rc14`/`rc14p`), live recovery supports **both amd64 and ARM64** (ARM64 verified at 2 vCPUs / 4096 MiB) and can include authorized 9P host shares, published ports, and non-secret host grant references. [Live checkpoint v1 contract](https://github.com/iron-water/Chrix/blob/main/api/live-v1/README.md) · [HotMachineStore](https://github.com/iron-water/Chrix/blob/main/product/HotMachineStore.cs)

## Start, checkpoint, fork, and restore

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

For ARM64, pass `--arch arm64` with matching ARM64 assets and kernel (`worker/chrix-kernel.dll`). Both `cat` commands output `ready` from guest tmpfs. `checkpoint` keeps the source running; `fork` captures the running source's current state into a new child (optional trailing label names the checkpoint for reuse); `restore` creates a child from a saved label even after the source stops; `live drop` stops and deletes a live child while leaving the parent and named checkpoints intact.

`live status` reports `running`, `processState`, `restored`, `backend`, and `workerPid`. Confirm `processState: true` and `restored: true` on a resumed child.

## Shares, published ports, and grants (P1)

Under [`api/live-v1/checkpoint.schema.json`](https://github.com/iron-water/Chrix/blob/main/api/live-v1/checkpoint.schema.json) and Machine API v1 (`share.*`, `port.*`, `permissions.*`):

- **9P shares (`shares[]`)**: Metadata stores the slot, mount tag, guest path, access ceiling (`ro`/`rw`), `grantRef`, `rootIdentity` (volume serial + 128-bit file ID), `msize`, active FIDs, and QID cache — never raw host paths. Restore re-verifies directory identity and ancestors against the broker's anchored root handle and rejects replaced roots or symlinks escaping the root. Host directories are **not** CoW-copied on fork. Active write FIDs become stale if tightened from `rw` to `ro`.
- **Published ports (`ports[]`)**: Only concrete IPv4 TCP/UDP bindings (`hostAddress`, `hostPort`, `guestPort`) are recorded; wildcards are disallowed. `snapshot.fork` **never inherits host listeners** — publish new ports on the child via `port.publish`. `snapshot.restore` defaults to `onPortConflict: fail` (`-32005`) and only reassigns a port when the caller explicitly requests `allocate`.
- **Host grants (`grants[]`)**: Only opaque immutable `grantRef` IDs are stored for `hostCommands`, `egress`, `sharedMemory`, and `compute` (never secrets, tokens, or vault entries). Effective child permissions are always the intersection of the checkpoint ceiling, current non-revoked source grants, current host policy/locks, and any caller tightening. Revoked grants cannot resurrect on restore.

Metadata uses UTF-8 JSON (up to 16 MiB) sealed with Windows DPAPI bound to the current user; raw RAM, kernel, state, and disk banks are validated by exact size and SHA-256 against the matched runtime and architecture (`62` for amd64, `183` for arm64).

## Run and cancel a guest command

```powershell
# Terminal 1
.\chrix.exe live exec wiki-live --id example-sleep -- /bin/sleep 60
# Terminal 2 (same Windows user, CHRIX_HOME, and runtime)
.\chrix.exe live cancel wiki-live --id example-sleep
```

`--id` is 1–64 ASCII characters (`[A-Za-z0-9._-]`, starting with letter/digit), `--cwd` is an absolute guest path, `--timeout` is 1–120 seconds, and `--stdin` takes up to 48 KiB (for larger raw binary streams without limits, use `chrixd` `exec.run` / `fs.write`). Cancelling terminates the guest process group and reports exit `130`.

## Cold disk CoW branching and rollback

When a reboot is acceptable (or for rapid command-level agent trial/error), [`product/Branching.cs`](https://github.com/iron-water/Chrix/blob/main/product/Branching.cs) provides stopped-disk CoW cloning (ReFS `FSCTL_DUPLICATE_EXTENTS_TO_FILE` block-clone / NTFS sparse copy) with ext4 superblock + SHA-256 checks:

```powershell
.\chrix.exe branch checkpoint work clean
.\chrix.exe branch checkpoints work
.\chrix.exe branch fanout work 3 --prefix try- --from-snapshot clean --group exp1
.\chrix.exe branch list work --group exp1
.\chrix.exe branch promote try-1 --target work --backup-label before-promote --discard-siblings
.\chrix.exe rollback work clean --keep-backup
.\chrix.exe branch prune work --group exp1
```

Branches default to `restricted --offline` with no inherited host shares or forwards. `fanout` supports 1–16 parallel isolated branches with rollback on partial failure; `promote` acquires ordered dual leases and atomically replaces `overlay.ext4` while preserving the target environment's `instanceId` and grants.

## What resumes and what resets

| At checkpoint | On restore / fork |
| --- | --- |
| Guest RAM, vCPU state, writable kernel state at `KW_PARK` | New Worker maps COW sections and resumes Linux tasks and PIDs. |
| Quiesced virtio queues and writable disk overlay | Devices rebind; child receives an independent writable overlay. |
| 9P root identity, FIDs/QIDs, port tuples, `grantRef` IDs | Identity re-checked; ports reset on fork (rebound/checked on restore); grants intersected with current policy. |
| Network streams and entropy | Established TCP streams reset; listening sockets remain usable; `boot_id` and RNG state rotate. |
| Host Fibers, handles, JIT cache, vsock streams | Freshly created per Worker; active Wayland/audio/Docker vsock streams drop with transport-reset and reconnect under new leases/epochs. |

Note: active cgroup v2 `EXE1` task admissions or configured task budgets currently conflict with live checkpoint capture so budgets cannot be bypassed via fork/restore. [Telemetry & Replay](https://github.com/iron-water/Chrix/wiki/Telemetry-and-Replay)
