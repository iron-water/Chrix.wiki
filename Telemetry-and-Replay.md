# Telemetry and Replay

[简体中文](https://github.com/iron-water/Chrix/wiki/Telemetry-and-Replay-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · FuFuCode integration](https://github.com/iron-water/Chrix/wiki/FuFuCode-Integration)

P7 adds three agent-oriented observability and determinism surfaces: kernel/lifecycle events (`events-v1`), real cgroup v2 task accounting and budgets (`EXE1`/`EXA1`/`EXA2`), and single-vCPU offline whole-machine deterministic replay. [`events-v1` contract](https://github.com/iron-water/Chrix/blob/main/api/events-v1/README.md) · [`ACCOUNTING.md`](https://github.com/iron-water/Chrix/blob/main/tests/telemetry/ACCOUNTING.md)

## Kernel & lifecycle events (`events-v1`)

- **Opt-in & redacted**: kernel capture is **off by default** (`events.configure {enabled, writePrefixes?, retentionSeconds?, expectedId?}`). Producers strip `argv`, `env`, `cwd`, executable names, file paths, host/IP/port, URL/DNS, stdout/stderr, and secrets *before* queuing.
  - `kernel.exec` emits on committed program exec (TGID only, no command text).
  - `kernel.connect` emits once per established outbound TCP IPv4/IPv6 connection, reporting only address family and class (`loopback`, `linkLocal`, `private`, `other`).
  - `kernel.fileWrite` emits on completed regular-file writes matching up to 8 explicit prefixes (emitting only `prefixIndex`, `captureRevision`, and `bytesWritten`).
- **Native handoff (`CHRXEVT1`)**: bounded 304-byte batches (up to 8 entries) copied at safe vCPU handoffs without blocking vCPUs or directly calling managed code.
- **Cursor, retention & gap semantics**: notifications arrive as `events.item` on the subscribing control connection (`{epoch, seq}` with decimal string `seq`). Memory holds a continuous suffix capped by per-machine `retentionSeconds` (`1..86400`) or global `4096` items / `8 MiB`; slow clients or overflows emit `stream.gap` (`retention`, `epochChanged`, `sourceLoss`, `ownerLoss`) rather than blocking producers.

## Task accounting & budgets (`EXE1`/`EXA1`/`EXA2`)

On amd64 kernels carrying the `CHRXACT1` marker (which also gates guest→host `AF_VSOCK:4040` connects to init-namespace `CAP_SYS_ADMIN`), passing `taskId` to `exec.run`, `exec.spawn`, or `pty.open` places the workload (and its children) inside a dedicated cgroup v2 leaf `/sys/fs/cgroup/chrix-exe1/<accountingId>` created with `clone3(CLONE_INTO_CGROUP)` and verified via `FILEID_KERNFS` handles.

| Metric | Machine scope | Task scope (`EXA1`/`EXA2`) |
| --- | --- | --- |
| `cpuTimeNs` | Summed OS-charged vCPU thread CPU time | `cpu.stat` `usage_usec` delta across the leaf cgroup |
| `retiredInstructions` | Guest user-mode retired instructions across engines | Supported when `EXA2` is negotiated (flag bit 32) |
| `memoryBytes` | Charged guest memory gauge | `memory.current` when leaf memcg is enabled |
| `diskWriteBytes` / `networkRxBytes` / `networkTxBytes` | Virtual device byte counters | **Unavailable** (setting a task budget on them is rejected `-32003`) |

- **Actions**: `pause` writes `cgroup.freeze` and confirms `frozen=1`; `terminate` writes `cgroup.kill` and confirms `populated=0`; `budget.resume` re-checks current limits before unfreezing. Clearing a budget does *not* implicitly unfreeze a paused task.
- **Parking evidence (`rc14p`)**: CPU and instruction limit breaches paused the task and delivered notifications; clearing limits resumed it. Three parking durations (`5.5 s`, `8 s`, `9.5 s`) reported `5,768 ms`, `8,181 ms`, and `9,654 ms`, with tasks exiting normally.
- Active task admissions or configured task budgets reject live checkpoint capture with conflict so budgets cannot be bypassed through fork/restore.

## Single-vCPU whole-machine replay

[`tests/replay/real.py`](https://github.com/iron-water/Chrix/blob/main/tests/replay/real.py) exercises the offline single-vCPU amd64 (`384 MiB`, cold boot) deterministic replay engine (`replay.record`, `replay.stop`, `replay.list`, `replay.start`, `replay.drop` — not an event log):

- Records a 128 KiB guest workload and external inputs, then verifies execution boundary, guest RAM digest, devices, console output, and secondary disk digest across replay runs.
- Each positive run pairs with a tamper negative test confirming divergence detection at the final record index.
- **`rc14`/`rc14p` receipts**:

| Receipt | Records | Final boundary | Normal replay | Tamper first divergence |
| --- | ---: | ---: | --- | ---: |
| `rc14-whole` | 13,353 | 283,712 | 1/1 passed | 13,352 |
| `rc14-whole-final` | 13,472 | 286,336 | 1/1 passed | 13,471 |
| `rc14p-whole` | 13,302 | 282,688 | **Failed — final RAM digest differed** | Not run |
| `rc14p-stable-a` | 13,422 | 284,992 | 5/5 passed | 13,421 |
| `rc14p-stable-b` | 13,475 | 286,080 | 5/5 passed | 13,474 |
| `rc14p-stable-c` | 13,221 | 280,768 | 5/5 passed | 13,220 |
| `rc14p-post-host` | 13,504 | 287,232 | 5/5 passed | 13,503 |

**Open finding**: in the single failed `rc14p-whole` replay, the execution boundary, retired instruction count, and virtual time all matched; only the final RAM digest differed. A separate 12-round diagnostic comparing 93,632 page digests and normalized Fiber refs showed no mismatch, and 20 subsequent formal replays across 4 new recordings passed (`43` component checks also passed). Because the original diff has not reproduced and its raw RAM was cleaned up by the harness, **root cause remains open**.
