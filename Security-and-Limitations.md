# Security and Limitations

[简体中文](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · FAQ](https://github.com/iron-water/Chrix/wiki/FAQ)

**Chrix at `7ee3e8d` (`rc14`/`rc14p`) is for trusted local development workloads.** The Worker is treated as untrusted at the Broker boundary using Windows AppContainer isolation as defense in depth. Formal independent security review remains open; do not deploy Chrix as a hostile-code containment boundary or public multi-tenant service.

## Security boundaries

| Boundary | Controls |
| --- | --- |
| **`chrixd` control & Docker pipes** | Non-elevated session required; explicit protected DACL (`CurrentUserOnly`), byte-mode JSON-RPC pipes (`chrix-<SID>`), `instanceId`/`expectedId` optimistic concurrency, and separate Docker pipes (`chrix-engine-<SID>`, `chrix-docker-<SID>`) that never alter `docker_engine`. |
| **Worker process** | Zero-capability Windows AppContainer + Job object limits; distinct lifetime from `chrixd` and Broker. |
| **Managed code & guest memory** | `AllowUnsafeBlocks=false` (no C# `unsafe` pointers into guest RAM); managed code runs only on normal managed thread stacks (no kernel→C# callbacks); DynJIT enforces strict W^X (writable during emit, read-only+executable on publish). |
| **Shares, ports & grants** | Explicit opt-in only; `restricted --offline` starts with zero shares, network, or forwards. 9P re-verifies volume serial + 128-bit file ID and rejects escaping symlinks. Wildcard listeners (`0.0.0.0`/`*`) are rejected; non-loopback or privileged ports require explicit opt-in. |
| **Secrets & egress proxy** | `SecretVault` stores secrets via Windows DPAPI (`CurrentUser`, explicit ACL). `SecretEgressProxy` keeps secrets in Broker memory only, selectively terminates TLS for secret rules, blocks SSRF/link-local/DNS-rebinding, and disables auto-redirect. |
| **Kernel-level isolation** | Landlock v11, BPF syscall verifier (no BPF JIT), fixed x86-64 `seccomp` ABI, three-layer gated `io_uring` (rejects `SQPOLL`/`NO_MMAP`/`IOPOLL`/`ZCRX`), and `CHRXACT1` restricting guest→host `vsock 4040` to init-ns `CAP_SYS_ADMIN`. |
| **Display, audio & compute** | Default-off per-run leases (`vsock 4044`, `4046`, `4047`, `4043`); Wayland uses checked chunked pixel copy (no full guest RAM mapping); clipboard is opt-in UTF-8 text only; `Chrix.Ui` passes `audio = null` to extensions. |
| **Events & task budgets** | Kernel events are off by default and redacted before queuing; task budgets enforce cgroup v2 `freeze`/`kill` and reject unattributable block/net task metrics (`-32003`). |
| **Audit sandbox** | Local-only offline read-only sandbox ([`AuditSandbox.cs`](https://github.com/iron-water/Chrix/blob/main/product/AuditSandbox.cs)) validated on trusted synthetic samples only (pending formal O1 sign-off before external untrusted input). |

## Checkpoint data

Live checkpoints contain guest RAM, writable kernel state, and disk overlay bytes — all potentially sensitive. Metadata JSON is sealed with Windows DPAPI bound to the current user (integrity/binding, **not** encryption of the raw RAM/kernel/disk banks). Every bank is checked by exact length and SHA-256 against the matched runtime and architecture on open. Keep checkpoints within the trusted local account and never publish raw diagnostic dumps.

## Open gates

| Gate / finding | Status |
| --- | --- |
| **Docker Desktop live coexistence (G5)** | **Open.** The test host had no Docker Desktop process, service, pipe, or `desktop-linux` context. Re-test via `tests/oci/amd64/integration.py --smoke --require-desktop`. |
| **`rc14p` initial replay RAM mismatch (G8)** | **Open.** First `rc14p-whole` replay failed on final guest RAM digest (boundary, retired instructions, and virtual time matched). Twenty subsequent replays across 4 new recordings passed, and a 12-round diagnostic saw no mismatch; root cause remains unconfirmed. |
| **Formal G5 performance qualification** | **Open.** Local `rc14` and `568690b` runs cover specific scenarios only. |
| **Clean Windows acceptance** | **Open.** Full clean-host validation with hardware virtualization disabled under a standard account remains pending ([`tests/clean-host/checks.md`](https://github.com/iron-water/Chrix/blob/main/tests/clean-host/checks.md)). |
| **Independent security review** | **Open.** Deferred until feature and performance baselines settle. |
| **Dependency, license & redistribution review** | **Open.** Required before redistributing complete binary bundles and guest images. |
| **Known capability boundaries** | Wayland pixel export uses checked copies (not zero-copy yet); task-level block/net attribution is unavailable; ARM64 guest GUI is untested; Windows on Arm host is unsupported; VirGL is limited opt-in only. |

## License

The repository root [`LICENSE`](https://github.com/iron-water/Chrix/blob/main/LICENSE) is custom **`APACHE2.0NC-1.0`**, which includes an Anthropic exclusion in section 10. Consult per-file SPDX identifiers, [`COPYING`](https://github.com/iron-water/Chrix/blob/main/COPYING) (GPLv2 where applicable), [`native/g2/NOTICE.md`](https://github.com/iron-water/Chrix/blob/main/native/g2/NOTICE.md), and third-party notices for assembled bundles and guest images.
