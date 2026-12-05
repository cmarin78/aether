# Aether Architecture

Aether separates compositor policy from operating-system and GPU mechanics through a strict hexagonal boundary. The compositor brain operates purely on typed domain state; all kernel, display, and input syscalls stay isolated behind a thin, replaceable native FFI layer.

## Architectural Layers

```
┌────────────────────────────────────────────────────────────────┐
│                  Compositor Core (Domain)                      │
│  • Scrollable Strip + Optional BSP Layout Engine               │
│  • Spring-Damper Physics (typed px / ms units)                 │
│  • Workspace & Multi-Output State Machine                      │
│  • Keybind & Window-Rule Engine + Typed Config                 │
│  • JSON IPC Server ($XDG_RUNTIME_DIR/aether.sock / aetherctl)  │
└───────────────────────────────┬────────────────────────────────┘
                                │ Typed Messages & Batched Damage
┌───────────────────────────────▼────────────────────────────────┐
│                   Wayland Protocol Codec                       │
│  wl_display · wl_registry · wl_compositor · wl_shm             │
│  xdg_wm_base / xdg_toplevel · wl_seat · wl_output              │
│  AF_UNIX wire framing + SCM_RIGHTS FD passing                  │
└───────────────────────────────┬────────────────────────────────┘
                                │ Minimal Native FFI Boundary
┌───────────────────────────────▼────────────────────────────────┐
│                Hardware & OS Boundary (FFI)                    │
│  DRM/KMS (atomic page-flip) · GBM + EGL/GLES2 / Vulkan         │
│  libinput · xkbcommon · libseat / systemd-logind · mmap        │
└────────────────────────────────────────────────────────────────┘
```

## Design Constraints

| Constraint | Target | Rationale |
|---|---|---|
| **CPU Frame Budget** | `< 2 ms` per frame | Preserves full 144–240 Hz VSync headroom for GPU compositing and client rendering. |
| **Memory Model** | Zero-GC, arena-backed | Eliminates stop-the-world jitter during fast scrolling and resize animations. |
| **Runtime Dependencies** | Native OS libraries only | No JVM, Node.js, Python, or Electron runtimes in the display stack. |
| **IPC Surface** | UNIX socket + JSON streams | Decouples status bars, launchers, and external tooling from compositor internals. |
| **Binary Integrity** | Cryptographically signed & sealed | Ensures end-to-end verification of published release binaries on Arch Linux. |

## Testing & Verification Tiers

1. **Tier 1 — Nested**: Runs inside an existing desktop session (`aether --nested`), isolating crashes to a single host window while running real Wayland clients.
2. **Tier 2 — Headless**: Offscreen SHM framebuffer (`aether --headless`) for CI pipelines, synthetic input sequences, geometry assertions, and visual snapshot diffs.
3. **Tier 3 — Bare-Metal**: Validated on Arch Linux guests in QEMU/KVM with `virtio-gpu` before running natively on TTY3 via `systemd-logind` or `seatd`.
