# Desktop and Linux Apps

[简体中文](https://github.com/iron-water/Chrix/wiki/Desktop-and-Linux-Apps-zh-CN) · [Wiki home](https://github.com/iron-water/Chrix/wiki/Home) · [Repository](https://github.com/iron-water/Chrix/blob/main/README.md) · [Next · Telemetry and replay](https://github.com/iron-water/Chrix/wiki/Telemetry-and-Replay)

P5 and P6 add a Windows desktop management app (`Chrix.Desktop`), a reusable Avalonia 12.1.3 component library (`Chrix.Ui`), and host-side Wayland/XWayland display, clipboard, WASAPI audio, and opt-in VirGL integration.

## `Chrix.Ui` & `Chrix.Desktop` (P5)

Both the standalone tray app [`ui/Chrix.Desktop`](https://github.com/iron-water/Chrix/blob/main/ui/Chrix.Desktop/) and the FuFuCode workspace page host the exact same `ChrixManagementView` from [`ui/Chrix.Ui`](https://github.com/iron-water/Chrix/blob/main/ui/Chrix.Ui/README.md). The UI keeps no separate machine database, secrets, terminal transcripts, or event journals — all state comes from `chrixd` via `Chrix.Sdk`.

| View | Role |
| --- | --- |
| Machines | Scoped list, creation wizard, start/stop/delete (confirmation required). |
| Images | Image catalog grouped by guest architecture (`amd64` / `arm64`). |
| Terminal | Guest `pty.open` over paired raw streams (bounded plain-text VT screen; not full xterm emulation). |
| Snapshots & branches | Named checkpoints, explicit cold/live fork, restore, drop, and branch tree navigation. |
| Statistics | Live machine/task counters and execution/budget outcomes from `metrics.get` / `events.*`. |
| Docker engine / isolated | Read-only views over the two independent Docker modes (never mutates Docker contexts). |
| Settings | Stopped-machine configuration, capability overview, bound grant summaries, and optional kernel capture toggles (plus lock metadata in FuFuCode). |
| Linux apps | Display status, preferences, authorized Wayland presentation slot, and standalone-only audio toggles. |

Desktop launch options:

- `--chrix-exe C:\abs\path\chrix.exe` — explicit daemon launcher path (no PATH search, elevation, or startup registry changes).
- `--idle-seconds N` (default `120`) or `--tray --resident` — mutually exclusive; only applies when Desktop starts a missing daemon.
- `--pipe NAME` / `--no-autostart` — connect to a specific local pipe without starting a daemon.

## Wayland & XWayland display (`vsock 2:4044`, P6)

[`api/wayland-v1`](https://github.com/iron-water/Chrix/blob/main/api/wayland-v1/README.md) defines the `CWLD` v1 binary protocol multiplexed over a single private virtio-vsock stream (`2:4044`, no IP/Windows port):

- Guest apps connect over a `0600` Unix socket (`XDG_RUNTIME_DIR`) to the guest relay, which forwards Wayland messages and `SCM_RIGHTS` FD sideband metadata (`shmPool`, `keymap`, `clipboardSink`, `clipboardSource`) to the host compositor (`ui/Chrix.Wayland`).
- **Default-off authorization**: display access requires an explicit broker lease bound to `(instanceId, runId, leaseGeneration)`. Revoking display immediately invalidates focus/input and resets the stream.
- **Clipboard**: opt-in UTF-8 text only (no files, paths, or background polling without focus/permission).
- **Restore & fork**: active vsock streams drop on checkpoint restore/fork; children default to display disabled and never hijack parent windows. Apps reconnect under a fresh lease/epoch (or supervised restart for non-reconnecting clients such as X11 `xterm`).
- **Local `rc14` results (amd64)**: `foot`, GTK3, Firefox local page, XWayland `xterm`, keyboard/mouse, bidirectional clipboard, restore, and fork passed. On the `xterm` case, checkpoint capture took `16,587 ms` and the child relaunched its X11 window.

**Pixel-transfer boundary**: current builds use checked chunked `readPixels`/`pixelData` copy (`softwareShm`) rather than zero-copy RAM page leasing. The compositor never receives the whole guest RAM section.

## WASAPI audio bridge (`vsock 2:4046`)

[`api/audio-v1`](https://github.com/iron-water/Chrix/blob/main/api/audio-v1/README.md) defines the standalone `AUD1` v1 PCM relay (interleaved `s16le`, 8000–96000 Hz, 1–2 ch) over virtio-vsock `2:4046`, bridging guest PulseAudio / PipeWire-Pulse to Windows WASAPI in user space (`ui/Chrix.Audio`).

- Available only in standalone `Chrix.Desktop` (`ChrixUiHostOptions.Workspace` passes `null` for audio so extensions cannot reach private audio ops).
- Playback is opt-in; microphone capture is a separate second opt-in that resets whenever playback is turned off.
- When no Windows audio endpoint exists, `hello` returns `unavailable (10)` explicitly instead of faking playback.
- **Local `rc14` result**: both PulseAudio and PipeWire-Pulse drained `9,600` silent frames through WASAPI.

## Finite opt-in VirGL (`vsock 2:4047`)

An explicitly authorized VirGL path is wired on virtio-vsock `2:4047` ([`product/VirglRuntime.cs`](https://github.com/iron-water/Chrix/blob/main/product/VirglRuntime.cs)). On `rc14`, `Mesa 26.0.8` passed a `16×16` readback test with `0` errors. It is strictly scoped as a limited opt-in path, not general-purpose GPU virtualization.

## Current limits

- Pixel presentation uses checked chunked copies (zero-copy export is not yet implemented).
- ARM64 guest GUI has not been tested.
- Headless Avalonia tests (`9` pages) and real-service automated checks (`33` checks) passed, plus standalone window/tray smoke checks, without equating headless runs to manual clicking.
- Microphone hardware quality, default-device hot switching, and native PipeWire `pw-cat` remain untested.
