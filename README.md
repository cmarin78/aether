<p align="center">
  <img src="assets/banner.jpg" alt="Aether — Sovereign 240 Hz Wayland Scrollable & Tiling Compositor" width="100%" />
</p>

<p align="center">
  <img src="assets/logo.jpg" alt="Aether Logo" width="120" />
</p>

<h1 align="center">Aether</h1>

<p align="center">
  <strong>Sovereign, high-refresh-rate (60–240 Hz) Wayland scrollable &amp; tiling compositor for Arch Linux.</strong>
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Arch%20Linux%20%7C%20Wayland-1793D1?style=flat-square&logo=archlinux&logoColor=white" />
  <img alt="Refresh Rate" src="https://img.shields.io/badge/target-60%E2%80%93240%20Hz%20(%3C2ms%20CPU)-38BDF8?style=flat-square" />
  <img alt="Distribution" src="https://img.shields.io/badge/distribution-Docs%20%26%20Signed%20Binaries-6366F1?style=flat-square" />
  <img alt="Status" src="https://img.shields.io/badge/status-1.0%20%2F%20Milestone%209-0F172A?style=flat-square" />
</p>

---

> **Repository Scope**
> This public repository distributes **official documentation, architectural specifications, and cryptographically signed & sealed release binaries**. The core implementation and source tree are not yet public and are intentionally excluded from this repository.

## Why Aether?

Aether is built from the ground up as a real Wayland compositor — not a terminal wrapper — designed for deterministic frame pacing on high-refresh-rate displays without garbage-collector pauses or heavy runtime layers.

| Principle | Guarantee |
|---|---|
| **Real Wayland Compositor** | Runs native Linux GUI and terminal clients (Ghostty, Kitty, Firefox, Chromium, VS Code) at full native GPU refresh rates. |
| **Zero-GC Frame Pacing** | Ahead-of-time native compilation with deterministic arena memory and no runtime GC pauses in the render loop. |
| **Strict `< 2 ms` CPU Budget** | Layout, spring-damper physics, and damage tracking stay within a 2 ms CPU budget to keep 144–240 Hz outputs tear-free. |
| **Protocol-First IPC** | Clean UNIX domain socket (`$XDG_RUNTIME_DIR/aether.sock`) with JSON request and event streams for `aetherctl`, bars, and launchers. |
| **Sealed Binary Integrity** | Official releases ship as cryptographically signed and sealed binaries for verifiable execution. |

---

## Core Architecture

Aether enforces a strict hexagonal boundary between compositor policy and OS/hardware interfaces:

| Layer | Responsibility |
|---|---|
| **Compositor Core (Domain)** | Scrollable horizontal column strip + optional BSP split layout engine, spring-damper camera & resize physics, workspace/output state machine, keybind & window-rule engine, typed configuration, and JSON IPC server (`aetherctl`). |
| **Wayland Protocol Codec** | Core Wayland wire framing (`wl_display`, `wl_registry`, `wl_compositor`, `wl_shm`, `xdg_wm_base` / `xdg_toplevel`, `wl_seat`, `wl_output`) plus the desktop shell (`zwlr_layer_shell_v1`, `zxdg_decoration_manager_v1`, clipboard and `ext-session-lock-v1`) over `AF_UNIX` sockets with `SCM_RIGHTS` file-descriptor passing. |
| **Hardware / OS Boundary** | Minimal native FFI layer covering `DRM/KMS` atomic modesetting, `GBM` + `EGL/GLES2` (or Vulkan) compositing, `libinput`, `xkbcommon`, `libseat` / `systemd-logind`, and `mmap` shared-memory pools. |

Read the full breakdown in [docs/architecture.md](docs/architecture.md).

---

## Execution Modes

Aether follows a three-tier runtime and verification model:

1. **Nested Mode (`aether --nested`)** — Runs inside an existing Wayland/X11 session, exposing an isolated `WAYLAND_DISPLAY` for safe day-to-day testing.
2. **Headless Mode (`aether --headless`)** — In-memory SHM/offscreen framebuffer for deterministic automated testing, synthetic input injection, and visual regression snapshots.
3. **Bare-Metal Arch Linux** — Direct `DRM/KMS` atomic page-flip and VSync over `/dev/dri/card0` via `systemd-logind` or `seatd` (validated first under QEMU/KVM `virtio-gpu`).

---

## Roadmap

| Milestone | Focus | Status |
|---|---|---|
| **M0 — Bootstrap & IPC** | `aetherctl` JSON IPC over `$XDG_RUNTIME_DIR/aether.sock` (`ping`, `version`) and headless layout engine tests | Implemented (private tree) — sealed binaries on the first release |
| **M1 — Wayland Handshake** | `wl_display`, `wl_registry`, `wl_compositor`, `wl_shm`, `xdg_shell` over `SCM_RIGHTS`; real clients in headless and nested mode | Implemented (private tree) — sealed binaries on the 0.2.0 release |
| **M2 — Scrollable Tiling & Physics** | Infinite horizontal scrollable strip, optional BSP split, spring-damper animations, typed configuration, keybinds, and window rules | Implemented (private tree) — sealed binaries on the 0.3.0 release |
| **M3 — Input, Workspaces & Outputs** | `libinput` + `xkbcommon` keymaps, real `wl_keyboard` / `wl_pointer`, dynamic workspaces, live IPC event subscriptions, and multi-output geometry | Implemented (private tree) — sealed binaries on the 0.4.0 release |
| **M4 — Bare-Metal Arch DRM/KMS** | Atomic modesetting, VSync page-flip, `libseat`/`logind` session switching, VT switching, and signed Arch `PKGBUILD` | Implemented (private tree) — sealed binaries on the 0.5.0 release |
| **M5 — Visual Polish & Session** | Typed dark appearance, GPU Dual Kawase blur with SHM fallback, and the decoupled `aether-session` / `aether-greeter` | Implemented (private tree) — sealed binaries on the 0.6.0 release |
| **M6 — Desktop Shell & Daily-Driver UX** | `zwlr_layer_shell_v1`, `zxdg_decoration_manager_v1`, clipboard, `ext-session-lock-v1`, and optional `aether-bar` / `aether-launcher` / `aether-lock` | Implemented (private tree) — sealed binaries on the 0.7.0 release |
| **M7 — DMA-BUF, Screencopy & XWayland** | `zwp_linux_dmabuf_v1` zero-copy GPU client import, `zwlr_screencopy_manager_v1` native capture, and optional on-demand XWayland bridge | Implemented (private tree) — sealed binaries on the 0.8.0 release |
| **M8 — Native Bar, Calendar & Workspaces** | Five configurable workspaces, `aether-bar` workspace clicks, `/proc` telemetry, typed `[bar]` controls and an interactive overlay calendar | Implemented (private tree) — sealed binaries on the 0.9.0 release |
| **M9 — Hyprland Keybinds & Live Cheatsheet** | Collision-free Hyprland-style defaults, native `exec` / `close` / `exit` / `help` actions, and a live overlay cheatsheet generated from `aetherctl keybinds` | Implemented (private tree) — sealed binaries on the 1.0.1 release |
| **M10 — Live Usability Audit** | Ten live scenarios against the installed package, the XKB mask of the modifiers on the wire, reclaimed client tables, and a GPU cursor and capture that match the display | Implemented (private tree) — sealed binaries on the 1.0.2 release |

See [docs/roadmap.md](docs/roadmap.md) for detailed deliverables per milestone, [docs/milestone-0.md](docs/milestone-0.md) for the Milestone 0 contract, [docs/milestone-1.md](docs/milestone-1.md) for the Milestone 1 contract, [docs/milestone-2.md](docs/milestone-2.md) for the Milestone 2 contract, [docs/milestone-3.md](docs/milestone-3.md) for the Milestone 3 contract, [docs/milestone-4.md](docs/milestone-4.md) for the Milestone 4 contract, [docs/milestone-5.md](docs/milestone-5.md) for the Milestone 5 contract and [docs/milestone-6.md](docs/milestone-6.md) for the Milestone 6 contract, and [docs/milestone-7.md](docs/milestone-7.md) for the Milestone 7 contract and [docs/milestone-8.md](docs/milestone-8.md) for the Milestone 8 contract, and [docs/milestone-9.md](docs/milestone-9.md) for the Milestone 9 contract.

---

## Live Usability Hotfix 1.0.1

The 1.0.1 package fixes the defects found in the first live session:
`wl_keyboard.key` carries the pure evdev code (`KEY_A = 30`,
`KEY_ENTER = 28`), the layout falls back to `XKB_DEFAULT_LAYOUT`,
`aether-session` starts and supervises `aether-bar` by default
(`--no-bar` / `AETHER_NO_BAR=1` opt out), the pointer arrow is drawn on
the DRM/GLES2 and shm paths, and the compositor reaps finished children
so no `defunct` processes remain. The Arch guest verification wrote
`AETHER_KEY_OK` from a real `foot` terminal with injected keyboard
events, opened and closed the help overlay with `Super+/` and `Esc`, and
confirmed the cursor in a live `grim` capture.

---

## Live Usability Audit 1.0.2

The 1.0.2 package is the result of a full live audit of the daily-driver
surface: ten scenarios were run against the **installed package** on a
real Arch guest, with a real keyboard, a real mouse, real captures of
the frame and the real `stderr` of every process of the session. The
audit found and fixed **thirty defects**, and every one of them is
covered by a regression test or by a scenario of the audit.

The fixes of the round touch the whole surface of the session:

- the **window of X11** reaches the strip: the bridge of the X server
  drains the queue of the library whole, redirects the windows that
  arrive and publishes the serial that binds a window to its surface,
  so the title, the border of the focus and the close of the window
  reach the right client;
- the **keys and the clicks of the overlays** reach the client that
  owns them: the number of a surface is private to its client, and the
  bar and the launcher can show a surface with the same number;
- the **clipboard of the session** lives: the keyboard of a client
  carries the keymap and nothing else, and the identifiers that the
  compositor creates for a client live in the space of the server, so
  `wl-copy` and `wl-paste` travel the selection between two clients
  without dying;
- the **terminal, the workspaces, the strip, the split, the resize, the
  launcher, the cheatsheet, the calendar and the lock screen** answer
  as a person expects, and the core stays under the 2 ms frame budget.

The full table of the defects, with the root cause of each one and its
regression test, lives in [docs/milestone-10.md](docs/milestone-10.md).

---

## Install on Arch Linux

The release ships the sealed binaries and `packaging/PKGBUILD`. Download the `1.0.2` tarball and the `PKGBUILD` from the release page, place them in the same directory and build the package:

```console
$ makepkg -si
```

The package installs `/usr/bin/aether`, `/usr/bin/aetherctl`, `/usr/bin/aether-session`, `/usr/bin/aether-xwm`, `/usr/bin/aether-greeter`, `/usr/bin/aether-bar`, `/usr/bin/aether-launcher`, `/usr/bin/aether-lock`, `/usr/lib/libaether_hw.so` and the Wayland session entry `/usr/share/wayland-sessions/aether.desktop`. The compositor starts on a TTY with `aether --drm`; the session entry starts `aether-session`, which exports the session environment and supervises the compositor. Without an explicit mode Aether detects the TTY and starts the DRM backend. The headless and nested modes remain available for testing. XWayland support is optional (`xorg-xwayland`); native screencopy capture is compatible with `grim`.

The sealed tarball is verified with:

```console
$ sha256sum -c SHA256SUMS
```

## Screenshots

The dark greeter and a live session with two terminals and a client of the protocol, rendered by the GBM + EGL/GLES2 path with the Dual Kawase blur:

<p align="center">
  <img src="assets/screenshots/greeter.png" alt="Aether dark greeter with the blurred backdrop" width="46%" />
  <img src="assets/screenshots/session-blur.png" alt="Aether session with two terminals and blur" width="52%" />
</p>

The desktop shell of Milestone 6: the exclusive layer-shell bar, the blurred overlay launcher and the session lock.

The zero-copy path and the XWayland bridge of Milestone 7, captured with the installed package on the GPU-accelerated Arch Linux guest:

<p align="center">
  <img src="assets/screenshots/dmabuf-gpu-client.png" alt="Aether with a zero-copy DMA-BUF client and a real terminal" width="52%" />
  <img src="assets/screenshots/xwayland-and-screencopy.png" alt="Aether with a real X11 client and native screencopy" width="46%" />
</p>

The native bar and interactive calendar of Milestone 8, captured from the installed package on the GPU-accelerated Arch Linux guest:

<p align="center">
  <img src="assets/screenshots/bar-widgets-workspaces.png" alt="Aether bar with five workspace indicators, CPU, memory, network and clock" width="100%" />
</p>
<p align="center">
  <img src="assets/screenshots/calendar-popup.png" alt="Aether monthly calendar in the overlay layer" width="72%" />
</p>

The 1.0 daily desktop and the live keyboard cheatsheet, captured from the installed package on the GPU-accelerated Arch Linux guest:

<p align="center">
  <img src="assets/screenshots/desktop-1.0.png" alt="Aether 1.0 desktop with the help button, workspaces and telemetry" width="100%" />
</p>
<p align="center">
  <img src="assets/screenshots/keybind-help-overlay.png" alt="Aether live keyboard cheatsheet in the overlay layer" width="82%" />
</p>

<p align="center">
  <img src="assets/screenshots/desktop-bar-launcher.png" alt="Aether layer-shell bar with two terminals and blur" width="52%" />
  <img src="assets/screenshots/launcher-overlay.png" alt="Aether overlay launcher filtering applications" width="46%" />
  <img src="assets/screenshots/lock-screen.png" alt="Aether session lock hiding the session" width="52%" />
  <img src="assets/screenshots/unlock-restored.png" alt="Aether session restored after unlock" width="46%" />
</p>

## Releases & Binary Verification

Pre-built signed & sealed binaries and checksums are attached directly to **GitHub Releases**. Source code will not be committed to this repository while the core implementation remains private.
