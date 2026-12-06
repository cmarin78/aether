# Aether Roadmap

Aether is developed incrementally from pure headless domain logic and IPC up to bare-metal Arch Linux `DRM/KMS` presentation.

## Milestones

### Milestone 0 — Bootstrap & IPC Skeleton
- Establish core workspace layout and signed & sealed binary release pipeline.
- Expose JSON IPC server on `$XDG_RUNTIME_DIR/aether.sock` with `aetherctl ping` and `aetherctl version`.
- Validate the scrollable layout engine with pure headless unit tests.

### Milestone 1 — Headless & Nested Wayland Handshake
- Implement core Wayland protocol primitives (`wl_display`, `wl_registry`, `wl_compositor`, `wl_shm`, `xdg_wm_base`, `xdg_toplevel`) with `SCM_RIGHTS` FD passing.
- Launch and render a real terminal client (e.g., Ghostty or Kitty) inside `aether --nested`.
- Enable offscreen frame capture in `aether --headless`.

### Milestone 2 — Scrollable Tiling & Spring Physics
- Implement Niri-style infinite horizontal scrollable column strip with optional BSP splits.
- Add spring-damper camera panning and window resize animations within the `< 2 ms` CPU frame budget.
- Add typed configuration, keyboard navigation, and declarative window rules.

### Milestone 3 — Input, Workspaces & Multi-Monitor
- Integrate `libinput` and `xkbcommon` keymaps.
- Add dynamic workspaces, multi-output geometry, and live IPC event subscriptions for external bars and launchers.

### Milestone 4 — Bare-Metal Arch Linux DRM/KMS
- Implement atomic modesetting, VSync page-flip, and `libseat` / `systemd-logind` session switching.
- Validate in QEMU/KVM (`virtio-gpu`) and bare-metal TTY3.
- Publish signed, sealed Arch Linux release binaries and `PKGBUILD`.

### Milestone 5 — Visual Polish, GPU Blur & Session Experience
- Add a cohesive dark default aesthetic (`[appearance]` typed config): deep dark surfaces, subtle inactive borders, crisp focused accents, and rounded corners.
- Implement GPU-accelerated Dual Kawase background blur (`GBM` + `EGL/GLES2` or Vulkan) with automatic fallback to solid/alpha dark rendering when 3D acceleration is unavailable, preserving the `< 2 ms` CPU frame budget.
- Ship optional, swappable companion session components decoupled from the compositor binary: `aether-session` (lightweight session supervisor for environment sync, portals, autostart, and clean logout/lock) and `aether-greeter` (optional cohesive login greeter compatible with `greetd`, replaceable by `sddm`, `ly`, or custom scripts).

### Milestone 6 — Desktop Shell Protocols & Daily-Driver UX
- Implement `zwlr_layer_shell_v1` (background, bottom, top, and overlay layers with exclusive zones adjusting the strip's usable viewport), `zxdg_decoration_manager_v1` (server-side decorations by default), real clipboard transfer via `wl_data_device`, and `ext-session-lock-v1`.
- Ship optional, swappable companion shell tools sharing Aether's dark + GPU blur aesthetic: `aether-bar` (layer-shell status bar driven by `aetherctl subscribe`), `aether-launcher` (overlay `.desktop` application launcher), and `aether-lock` (session lock client wired into `aether-session`).
- Validate full daily-driver workflows inside the GPU-accelerated Arch Linux VM with live screenshots and updated Arch `PKGBUILD` (`0.7.0`).

### Milestone 7 — Zero-Copy GPU Clients (DMA-BUF), Screencopy & XWayland
- Implement `zwp_linux_dmabuf_v1` with zero-copy `EGLImage` GPU texture import (supporting explicit format/modifier negotiation and graceful SHM fallback) so GPU-accelerated Wayland apps (browsers, terminals, video, games) composite at 60–240 Hz without CPU buffer copies.
- Implement `zwlr_screencopy_manager_v1` for native full-output and region screenshots/recording (compatible with `grim` and portal-based screen sharing).
- Add optional on-demand XWayland integration (`[xwayland] enabled = true/false`, lazy-spawned `Xwayland -rootless` with X11 WM bridge into the scrollable strip and clipboard sync) for legacy X11 applications.
- Validate real GPU clients (`vkcube`/`glmark2`/`foot`/browser), native screencopy, and XWayland apps inside the GPU-accelerated Arch Linux VM (`0.8.0`).

### Milestone 8 — Native Bar Widgets, Interactive Calendar & Configurable Workspaces
- Initialize **5 configurable workspaces by default** (`[workspaces] count = 5`), rendered in `aether-bar` as selectable **dots or numbers** (`[bar] workspace_style = "dots" | "numbers"`), showing active, occupied, and empty states and switchable via both **keyboard shortcuts** (`Super+1..5`) and **mouse click** (`wl_pointer` hit-testing in `aether-bar`).
- Add zero-runtime **native system telemetry widgets** to `aether-bar` reading Linux `/proc` directly: **CPU usage**, **memory usage**, and **network status/throughput** (configurable visibility and refresh interval without touching the compositor's `< 2 ms` frame budget).
- Add an **interactive calendar popup** triggered by clicking the clock/date in `aether-bar` (rendered on a `zwlr_layer_shell_v1` overlay with Aether's dark + GPU Dual Kawase blur aesthetic, highlighting today, with previous/next month navigation and clean dismiss).
- Validate interactive pointer clicks, keyboard workspace switching, live system telemetry, and calendar popup rendering inside the GPU-accelerated Arch Linux VM (`0.9.0`).

### Milestone 9 — Hyprland-Familiar Keybinds & Interactive Help Cheatsheet
- Adopt conflict-free, **Hyprland-familiar default keybindings** (fully overridable via `[keybind]`): terminal (`Super+Return` / `Super+Q`), close focused window (`Super+C` via real `xdg_toplevel.close` / `WM_DELETE_WINDOW`), launcher (`Super+R` / `Super+D`), session exit (`Super+M`), lock (`Super+Alt+L`), directional focus (`Super+H/J/K/L` and `Super+Arrows`), move (`Super+Shift+H/J/K/L` and `Super+Shift+Arrows`), split (`Super+V`), full-width toggle (`Super+F`), workspace switching (`Super+1..5` and `Super+Shift+1..5`), config reload (`Super+Shift+R`), and help toggle (`Super+/` / `Super+F1`).
- Add a **live keybind help overlay** triggered via keyboard (`Super+/` / `Super+F1`) or a dedicated clickable **`?` button in `aether-bar`**, reading active bindings live from the compositor via IPC (`aetherctl keybinds`) so custom overrides always stay in sync, rendered with Aether's dark + GPU Dual Kawase blur aesthetic.
- Validate real keybind actions (`close`, `exec`, help toggle via keyboard and bar click) inside the GPU-accelerated Arch Linux VM with live screenshots (`1.0.0`).
- Implemented in the private tree; the `0.8.0` release carries the sealed binaries and the Arch package.

### Milestone 8 — Native Bar Widgets, Interactive Calendar & Configurable Workspaces
- Add five configurable workspaces with scalable `Super+N` / `Super+Shift+N` bindings.
- Make the bar interactive with pointer routing and hit-tested workspace indicators.
- Read CPU, memory and network from `/proc` in the decoupled bar process, with typed `[bar]` controls and live reload.
- Add an overlay monthly calendar on the clock with month navigation, today highlight and clean dismissal.
- Verify the desktop shell and the calendar on the GPU-accelerated Arch Linux guest; seal `0.9.0`.
- Implemented in the private tree; the `0.9.0` release carries the sealed binaries and the Arch package.

### Milestone 9 — Hyprland-Familiar Keybinds & Interactive Help
- Ship collision-free Hyprland-style defaults for applications, session, focus, move, split, resize and workspaces.
- Implement native `exec`, `close`, `exit` and `help` actions with IPC equivalents.
- Add a live cheatsheet in the overlay layer, opened from the bar `?` button or `Super+/`, generated from the current `[keybind]` table.
- Validate the full desktop in the GPU-accelerated Arch Linux guest; seal `1.0.0`.
- Implemented in the private tree; the `1.0.0` release carries the sealed binaries and the Arch package.

### Milestone 10 — Live Usability Audit
- Run ten live scenarios against the **installed package** on a real Arch guest: a clean start, a burst of a hundred and thirty keys in a terminal, the five workspaces by keyboard and by mouse, the strip with its split and its resize, the launcher, the cheatsheet, the calendar, the lock screen, a client of X11 with the clipboard, and the inspection of every capture of the frame.
- Repair every defect at its root: the mask of the modifiers on the wire, the tables of the client that must not grow, the window of X11 that must reach the strip, the owner of the keys of an overlay, the identifiers that the compositor creates for a client, and the frame budget of the core.
- Cover every defect with a regression test or with a scenario of the audit, and keep the suite green with the frame under 2 ms.
- Seal the `1.0.2` package with the Arch `PKGBUILD` and the digests of the release.
- Implemented in the private tree; the `1.0.2` release carries the sealed binaries and the Arch package.
