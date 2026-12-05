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
