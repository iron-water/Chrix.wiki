# Performance

[简体中文](https://github.com/iron-water/Chrix/wiki/Performance-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · Security and limits](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations)

The tables below report local development measurements separated by build, baseline, and methodology. Results depend on host hardware, image contents, and cache state. **Formal G5 performance qualification across the full matrix remains open.**

## `rc14` local measurements (December 22, 2026)

| Scenario | Observed result | Scope & caveat |
| --- | --- | --- |
| **PostgreSQL template reuse** (`chrix` isolated Docker) | Cold create-to-healthy **`183.688 s`** → restores **`26.444 s`**, **`25.523 s`** | Same-key fresh volume restores; pre-populated volumes or served traffic force cold start. |
| **`npm install` vs WSL2** (10 paired runs) | Chrix median **`23.1545 s`**, WSL2 median **`2.6658 s`**, ratio **`8.6857`** | Standalone paired run; separate workload/environment from `agent-ops` below. |
| **`agent-ops` diagnostic suite** (11 workloads × 8 pairs = 88 pairs) | Geometric mean p50 ratio **`2.7573`** | Fixed `rc14` manifest through the dedicated daemon (`runs/rc14-ops-daemon/`). |
| **ARM64 30-item matrix** (2 paired groups) | Total elapsed median ratios **`0.9927`** and **`0.9565`**; readiness `+11.06 ms` / `+15.39 ms` | Valid only for the sampled command/hash matrix; ARM64 has no performance-parity target. |
| **XWayland `xterm` checkpoint capture** | **`16,587 ms`** | Includes capture of running X11 guest; child relaunches window on restore. |

## `568690b` unified native core baseline (December 20, 2026)

### Paired `npm install` (1 vCPU, 1536 MiB, Chrix vs Chrix control `426f714`)

One warm-up pair excluded. Ratio = candidate elapsed ÷ control elapsed.

| Pair | Candidate (s) | Control (s) | Candidate / control |
| ---: | ---: | ---: | ---: |
| 1 | 21.514 | 22.061 | 0.9752 |
| 2 | 21.477 | 22.543 | 0.9527 |
| 3 | 21.722 | 23.202 | 0.9362 |

Median ratio: **`0.9527`** (~4.7% faster than the `426f714` Chrix control build on this sample).

### Single-vCPU execution counters (`M0` `426f714` → `M2` unified native core)

| Counter | M0 | M2 |
| --- | ---: | ---: |
| Guest instructions | 12,066,676,949 | 12,160,627,809 |
| Managed returns | 99,639 | 84,789 |
| Managed returns / 1M instructions | 8.2574 | 6.9724 |
| `MARKCODE` | 10,865 | 0 |
| `SMC` | 3,333 | 3,253 |
| `aot_sync_context` | 114,408 | 21,256 |

### Busy live fork (4 vCPUs, 512 MiB)

| Counter | Observed value | Interpretation |
| --- | ---: | --- |
| `requestToReadyMs` | `14,120 ms` | Total time from fork request to child readiness (not just pause time). |
| `deltaWorkingSetBytes` | `213,995,520 B` | Change in summed resident working sets of parent + child brokers/Workers (shared pages may be counted per process). |
| `deltaPrivateBytes` | `700,628,992 B` | Change in private committed bytes across the same process set (plan capacity for both RAM and commit). |

## Reproducing comparisons

- Record exact runtime/image digests, guest arch, vCPU count, RAM, cache state, and exit status for every run.
- Use [`tests/agent-ops/README.md`](https://github.com/iron-water/Chrix/blob/main/tests/agent-ops/README.md) (8 pairs diagnostic, ≥10 candidate, ≥20 release), [`tests/perf-matrix/README.md`](https://github.com/iron-water/Chrix/blob/main/tests/perf-matrix/README.md), [`tests/live/busy_fork.py`](https://github.com/iron-water/Chrix/blob/main/tests/live/busy_fork.py), and [`tools/chrix-compare.py`](https://github.com/iron-water/Chrix/blob/main/tools/chrix-compare.py).
- High-memory compiler validation ([`tests/software/cc1-memory.py`](https://github.com/iron-water/Chrix/blob/main/tests/software/cc1-memory.py)) passed at 8 vCPUs with 4 GiB and 8 GiB guest RAM (`5,120 MiB` written).
