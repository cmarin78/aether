# Milestone 0 — Bootstrap & IPC Skeleton

Milestone 0 establishes the architectural skeleton of **Aether**: strict hexagonal module boundaries, the zero-GC scrollable layout domain core, the JSON IPC contract over UNIX domain sockets, and the sealed binary release pipeline. It does not draw frames or speak Wayland yet — it proves that the domain core stays pure, the `< 2 ms` CPU frame budget holds, and external clients can talk to the compositor daemon.

The private source tree lives outside this public repository. What follows is the public behavioral contract for Milestone 0.

---

## 1. Architectural Boundaries

Aether enforces a strict hexagonal split across four isolated responsibilities:

| Module | Responsibility | Allowed Dependencies |
|---|---|---|
| **Domain Core** | Flat arena state, scrollable horizontal column strip, workspaces, outputs, focus, and spring-damper camera physics. | None (pure domain, no OS or I/O). |
| **IPC Layer** | Line-delimited JSON request/response protocol and UNIX domain socket server. | Domain Core only. |
| **Native Hardware Boundary** | Minimal C ABI (`libaether_hw`) isolating OS, DRM/KMS, input, and shared-memory primitives. | None (OS/hardware FFI only). |
| **Composition Root & CLI** | `aether` daemon wiring the three layers together, plus the `aetherctl` IPC client. | Orchestrates the layers above. |

The domain core never opens a socket, touches a device node, or allocates dynamically inside a frame.

## 2. Domain Core & Frame Budget

Compositor state lives in a **flat numeric arena** allocated once up front — no dynamic heap allocator and no garbage collector ever run during frame stepping.

The scrollable strip model enforces:
- Each column is either a **ratio** of the usable viewport width or a **fixed width** in pixels.
- Columns are separated by a configurable gap and padded at both ends of the strip.
- The camera pans only when the focused column leaves the padded viewport; columns wider than the viewport are centered.
- Camera motion is driven by a **spring-damper integrator** (stiffness and damping in `px` / `ms`) stepped per frame.

Headless unit tests verify layout geometry, keyboard navigation, multi-workspace / multi-output state, and frame-time budget: a full 32-column strip with layout calculation, scrolling, and spring integration runs well under the **`< 2 ms`** CPU frame target.

## 3. IPC Contract (`aetherctl`)

The daemon listens on `$XDG_RUNTIME_DIR/aether.sock` (falling back to `/tmp/aether.sock` when `XDG_RUNTIME_DIR` is unset). Requests and responses are single-line JSON objects; every response includes an `"ok"` boolean field.

| Request | Response |
|---|---|
| `{"command":"ping"}` | `{"ok":true,"result":"pong"}` |
| `{"command":"version"}` | `{"ok":true,"result":{"name":"aether","version":"0.1.0","protocol":1,"milestone":0}}` |
| `{"command":"layout"}` | `{"ok":true,"result":{…}}` — active output, active workspace, viewport, focus, camera, and column geometry. |
| Malformed / unknown command | `{"ok":false,"error":"..."}` |

CLI usage:

```console
$ aetherctl ping
pong
$ aetherctl version
{"ok":true,"result":{"name":"aether","version":"0.1.0","protocol":1,"milestone":0}}
$ aetherctl layout
{"ok":true,"result":{"active_output":0,"active_workspace":0,…}}
```

`aetherctl` exits with status `1` when the daemon is unreachable.

## 4. Sealed Releases

Official release packages distributed via GitHub Releases include:
- Cryptographically signed and sealed `aether` and `aetherctl` binaries.
- The native hardware boundary library (`libaether_hw.so`).
- A verified `SHA256SUMS` manifest.

Signing keys never enter the repository.

## 5. Tier 3 Verification Environment (Arch Linux VM)

To validate upcoming Wayland and DRM/KMS releases safely before bare-metal TTY3 deployment, Aether's Tier 3 test target is a reproducible **Arch Linux QEMU/KVM guest with `virtio-gpu`** registered in `libvirt` (visible in `virt-manager`) and pre-provisioned with `wayland`, `foot`, `ghostty`, `mesa`, `libinput`, `xkbcommon`, and `seatd`.

## 6. Readiness for Milestone 1

With the hexagonal core, JSON IPC, sealed release pipeline, and Arch Linux `virtio-gpu` test environment verified in Milestone 0, the next milestone (**M1 — Headless & Nested Wayland Handshake**) introduces core Wayland wire framing (`wl_display`, `wl_registry`, `wl_compositor`, `wl_shm`, `xdg_wm_base`, `xdg_toplevel`) over `AF_UNIX` with `SCM_RIGHTS` file-descriptor passing.
