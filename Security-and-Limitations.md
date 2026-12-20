# Security and Limitations

[简体中文](https://github.com/iron-water/Chrix/wiki/Security-and-Limitations-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · FAQ](https://github.com/iron-water/Chrix/wiki/FAQ)

**Chrix at `568690b` is for trusted local development workloads.** The project treats the Worker as an untrusted component at the broker boundary and uses Windows process isolation as defense in depth. An independent review of the current build and its full set of boundaries is still open. Public workloads and use as a hostile-code containment service are outside the supported scope. [Repository README](https://github.com/iron-water/Chrix/blob/main/README.md)

## Host access and execution

| Boundary | Controls in the current design |
| --- | --- |
| Worker process | The native launcher uses a zero-capability Windows AppContainer, Job limits and an explicit set of host resources. The broker and the Worker have distinct roles and lifetimes. [Worker isolation](https://github.com/iron-water/Chrix/blob/main/native/g3/isolated-process.cpp) · [Runtime ownership](https://github.com/iron-water/Chrix/blob/main/native/g3/runtime-owner.cpp) |
| Broker, files and network | Local control identifies the environment instance. Host I/O is mediated by the broker, with separate policies for host directory grants, mode, network access and forwards. The example `restricted --offline` guest begins with none of these grants. [Environment policy](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L23-L75) · [Broker](https://github.com/iron-water/Chrix/blob/main/product/Broker.cs) |
| Guest memory and generated code | The software MMU checks bounds, access permissions and generations. Online translation follows W^X. The runtime makes a generated code page read-only and executable before entering it. C# guest access uses checked APIs and runs on managed stacks. [Checked memory](https://github.com/iron-water/Chrix/blob/main/native/g2/managed/Memory.cs) · [DynJIT](https://github.com/iron-water/Chrix/blob/main/tools/aot/aot_dynjit.h) |
| Virtual devices | The Worker validates queue geometry, descriptor ranges and ownership before processing device I/O. Checkpoint capture waits for active DMA and vCPUs to reach a quiescent point. [Virtio](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/Virtio.cs) · [Worker live state](https://github.com/iron-water/Chrix/blob/main/native/g3/managed/HotState.cs) |
| Agent tools | Local calls and scoped MCP operations use the broker control plane. FuFuCode guest command routing is opt-in and applies to a Chrix-managed view. A guest-directed command with an invalid binding or path fails at that boundary. [MCP entry](https://github.com/iron-water/Chrix/blob/main/product/Mcp.cs) · [FuFuCode host adapter](https://github.com/iron-water/Chrix/blob/main/integrations/FuFuCode/Host/Chrix.FuFuCode.Host/ChrixHostIntegration.cs) |

`restricted` limits host capabilities and can use an explicitly configured read-only share. Omitting the profile selects `trusted`, which enables networking unless `--offline` is set. The profile names describe the configured grants. Both profiles are for trusted workloads today. Live capture and restore impose additional constraints on shares, forwards and host grants. [Profile rules](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L43-L45) · [Live admission](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Workspace.cs#L111-L136)

## Checkpoint data

A live checkpoint holds guest memory, writable kernel state and a disk overlay, all of which can contain credentials or private data. Keep the checkpoint files within the trusted local account and protect any diagnostic copies. The metadata seal uses Windows DPAPI bound to the user and covers the metadata digest. The seal does not encrypt the RAM, kernel, device or disk files. Their SHA-256 digests, exact lengths and identities are checked when they are opened for restore. [Checkpoint storage and validation](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/HotMachineStore.cs#L14-L70)

Native restore requires the original environment identity and matching root, initramfs, kernel and shim builds and CPU and RAM shape. The restored Worker gets a fresh resource binding and a restricted child environment. Old Fiber stacks, handles, CLR objects, JIT process memory and TCP stream continuity are outside the checkpoint contract. [Worker restore preparation](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/HotMachineStore.cs#L139-L160) · [Child environment policy](https://github.com/iron-water/Chrix/blob/568690ba1217f946214b376301e71c1443dc9cec/product/Branching.cs#L1092-L1117) · [Live Machine](https://github.com/iron-water/Chrix/wiki/Live-Machine#what-resumes)

## Open gates

| Gate | Remaining work |
| --- | --- |
| **G5 performance acceptance** | Complete the formal workload matrix using matching fixtures, repeatable cold and warm conditions, paired measurements and correctness checks. Existing local results cover specific scenarios. |
| **Clean Windows acceptance** | Validate a prepared runtime on a clean Windows x64 system without virtualization support under a normal user account. Cover offline startup, workload execution, shutdown and cleanup. |
| **Independent security review** | Review the exact runtime and policies after feature and performance work has settled. Broker authorization, process isolation, translation, device concurrency, file and network grants, and malformed state handling are in scope. |
| **Dependency, license and redistribution review** | Review the exact binaries, guest distributions, runtime packs, dependencies, notices and corresponding source before public redistribution. |
| **ARM64 live restore** | ARM64 guests use the existing cold-disk workflow. The native live machine contract applies to amd64. |

[Repository README](https://github.com/iron-water/Chrix/blob/main/README.md)

## Source and package terms

The root `APACHE2.0NC-1.0` license includes an Anthropic exclusion in section 10. Consult the repository's license files and the notices and SPDX identifiers on the files you use. The adapted Linux kernel, derived code, guest distribution packages and separate third-party tools carry their own applicable terms. The public source tree and a locally assembled development package have different contents. A formal release and redistribution review for a complete package remain pending. [LICENSE](https://github.com/iron-water/Chrix/blob/main/LICENSE) · [COPYING](https://github.com/iron-water/Chrix/blob/main/COPYING) · [AArch64 provenance](https://github.com/iron-water/Chrix/blob/main/native/g2/NOTICE.md) · [Bundle inputs and notices](https://github.com/iron-water/Chrix/blob/main/tests/public-build/inputs.md)
