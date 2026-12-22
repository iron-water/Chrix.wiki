# Docker and Containers

[简体中文](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · Desktop and Linux apps](https://github.com/iron-water/Chrix/wiki/Desktop-and-Linux-Apps)

Chrix implements **two independent Docker-compatible endpoints** (P3 and P4) speaking Docker Engine API HTTP/1.1 over `CurrentUserOnly` Windows named pipes. They never share container state, never alter the default `docker_engine` pipe, and never fall back to each other. [`docker-v1` contract](https://github.com/iron-water/Chrix/blob/main/api/docker-v1/contract.json) · [`DockerEndpoints.cs`](https://github.com/iron-water/Chrix/blob/main/product/Docker/DockerEndpoints.cs)

| Mode | Docker context | Named pipe | State owner | Backend |
| --- | --- | --- | --- | --- |
| **Engine (P3)** | `chrix-engine` | `\\.\pipe\chrix-engine-<SID>` | Guest `dockerd` | Real `dockerd`/`containerd`/`runc` inside an amd64 (or ARM64) engine machine with persistent data disk, reached over private virtio-vsock `2:4045`. |
| **Isolated (P4)** | `chrix` | `\\.\pipe\chrix-docker-<SID>` | `chrixd` | Host-managed resource store orchestrating per-placement guest `containerd`, verified read-only EROFS layers, persistent BuildKit builder, scoped Ryuk, and pre-warmed container templates. |

Enable the modes explicitly when launching `chrixd`:

```powershell
.\chrix.exe daemon --docker-engine ENGINE_NAME --docker-isolated .\isolated-config.json
```

When Docker Desktop is installed, Chrix preserves the existing current context rather than overwriting it. Standard Docker CLI, Compose, and Buildx binaries work unmodified against an explicit context (`docker context create` or `DOCKER_HOST=npipe:////./pipe/...`).

## Engine mode (`chrix-engine`, P3)

- Proxies HTTP/1.1 (including `Content-Length`, chunked transfer, keep-alive, and `Connection: Upgrade` hijack) over private vsock port `2:4045` authenticated with a 32-byte per-run bootstrap key held in guest root-only tmpfs.
- Intercepts host bind mounts (`HostConfig.Binds` / `Mounts[type=bind]`) and port bindings (`PortBindings` / `PublishAllPorts`) through P1 `share.*` (9P, preserving volume + 128-bit file ID identity) and `port.*` (loopback `127.0.0.1` by default, wildcards rejected).
- Supports persistent containers and volumes across `dockerd` restarts, two-service Compose projects with service-name DNS, offline builds, and **live engine forks** (forked child keeps guest processes running with isolated disk writes and zero inherited Windows listeners).

## Isolated mode (`chrix`, P4)

- Negotiates API versions **1.44–1.48** (49 declared P4 routes; unsupported routes return explicit `501`, missing resources `404`).
- **Placement policy**: groups containers by `chrix.placement=container` label, `org.testcontainers=true`, `com.docker.compose.project` (one VM per Compose project with isolated internal DNS and no automatic cross-project reachability), or standalone per-container VM.
- **Content-addressed image store**: verified OCI descriptors deduplicated as read-only EROFS layers using `RangeImageStore` download/resume.
- **BuildKit builder**: persistent BuildKit worker machine supporting both tar and `h2c` BuildKit session upgrades.
- **Testcontainers & Ryuk**: runs a real Ryuk container talking through a scoped relay to the isolated facade — it can inspect and retire *only* resources belonging to its session labels.

## Pre-warmed container template reuse

In isolated mode, Chrix computes a canonical SHA-256 template key over immutable platform manifest digest, normalized `Env`, `Entrypoint`, `Cmd`, and mount descriptors. Once a container signals readiness (healthcheck pass or authorized Machine API `docker.template.markReady`) **before** any external workload traffic arrives, Chrix captures a live checkpoint template; subsequent matching starts with fresh empty volumes restore straight into ready state with rotated identity and entropy.

- Pre-populated data volumes, distinct keys, or containers that already served external requests **force a cold start** (preventing state leaks between runs).
- **Local `rc14` measurement (PostgreSQL)**: cold create-to-healthy took **`183.688 s`**; two same-key restores took **`26.444 s`** and **`25.523 s`**, with independent SQL writes and verified cold fallback on populated mounts or published-port traffic.

## Local acceptance & open item

On `rc14` (and ARM64 dual-endpoint registration):

- Both `chrix-engine` and `chrix` passed unmodified **Testcontainers PostgreSQL and Redis** suites, real **Ryuk** cleanup, Compose project DNS isolation, persistent restarts, engine live fork, and BuildKit session/legacy digest equivalence (image config, layers, and manifest digests matched; archive tag/bytes differed).
- **Open item**: live coexistence with a running **Docker Desktop** daemon remains untested because the test host had no Docker Desktop process, service, pipe, or `desktop-linux` context. Re-test entry point: [`tests/oci/amd64/integration.py`](https://github.com/iron-water/Chrix/blob/main/tests/oci/amd64/integration.py) (`--smoke --require-desktop`).
