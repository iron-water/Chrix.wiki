# Reading the performance results

[简体中文](https://github.com/iron-water/Chrix/wiki/Performance-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix) · [Next · Security and limits](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations)

The December 20, 2026 development runs measured installation time, live fork latency and memory use separately. These examples show how to read the numbers recorded during development of `568690b`. Results depend on the host, builds and workload. The full G5 qualification remains open.

## A paired npm run

Both sides ran the frozen install workload on the same host with one virtual CPU and 1536 MiB of RAM. The reference was a Chrix control build based on `426f714`. One warm-up pair was excluded. For each measured pair, divide the candidate time by its matching control time. The table reports host elapsed time in seconds.

| Pair | Candidate (s) | Control (s) | Candidate / control |
| ---: | ---: | ---: | ---: |
| 1 | 21.514 | 22.061 | 0.9752 |
| 2 | 21.477 | 22.543 | 0.9527 |
| 3 | 21.722 | 23.202 | 0.9362 |

The median of the three ratios was **0.9527**. That corresponds to about **4.7% less elapsed time** for this sample. The denominator was another Chrix build. Comparing against WSL2 or evaluating a different workload requires a separate run. Three measured pairs are too few to characterize tail latency. [Frozen inputs](https://github.com/iron-water/Chrix/blob/main/tests/npm-install/README.md) · [Ubuntu workload](https://github.com/iron-water/Chrix/blob/main/tests/software/native-ubuntu.py)

## A busy live fork

One run with **4 vCPUs and 512 MiB** used the assembled amd64 runtime. A guest task kept computing and maintained a loopback connection while the parent was captured. The child resumed in another Worker.

| Counter | Observed value | Interpretation |
| --- | ---: | --- |
| `requestToReadyMs` | 14,120 ms | Elapsed from the fork request to child readiness. This includes more than the pause for capture. |
| `deltaWorkingSetBytes` | 213,995,520 B | Change in the summed resident working sets of the parent and child brokers and Workers relative to the parent before the fork. Shared pages can appear in multiple processes. |
| `deltaPrivateBytes` | 700,628,992 B | Change in private committed bytes over the same process set. It measures a different resource from resident memory. |

The case also checked process continuity, a reset TCP stream, listener reuse and diverging entropy. Admission decisions need both RAM and commit headroom. Record the CPU count, image, RAM and runtime file identities before comparing another run. [Runner and assertions](https://github.com/iron-water/Chrix/blob/main/tests/live/busy_fork.py)

Run from the repository root with a prepared Ubuntu amd64 runtime containing guest Python 3. Adjust the path to the runtime you assembled. The test creates its own temporary guest home.

```powershell
$cli = (Resolve-Path '.work/runtime-amd64/chrix.exe').Path
python -B -u tests/live/busy_fork.py --cli $cli --cpus 4 --ram 512 --out .work/busy-4c-512.json
```

## Choose the right comparison

- **Command latency**. Compare a new CLI invocation with another new invocation. Compare persistent sessions separately. The [agent harness](https://github.com/iron-water/Chrix/blob/main/tests/agent-ops/README.md) uses eight diagnostic pairs by default, at least ten for a candidate and twenty for a release. Keep skips and errors in the report.
- **Translation changes**. Record cache state and the DLL identity. The [offline comparison runner](https://github.com/iron-water/Chrix/blob/main/tests/perf-matrix/w3_offline_compare.py) compares DynJIT alone with the hybrid AOT configuration and can reanalyze its saved runs. Its comparison is separate from the historical npm table above.
- **CPU, memory and I/O**. The [workload matrix](https://github.com/iron-water/Chrix/blob/main/tests/perf-matrix/README.md) checks output identity before comparing rates. Report cold and warm caches, guest disks and shared directories separately. For elapsed time lower is better. For throughput higher is better.
- **Large memory**. The [compiler workload](https://github.com/iron-water/Chrix/blob/main/tests/software/cc1-memory.py) completed at 4 and 8 GiB with eight vCPUs. The 8 GiB case wrote 5,120 MiB. This checks usable high memory. It gives no scaling factor for a different compiler or application.
