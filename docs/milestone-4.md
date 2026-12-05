# Milestone 4 — Bare-Metal Arch Linux DRM/KMS

Milestone 4 takes Aether out of the window of the host and gives it the display of the machine. The compositor owns `/dev/dri/card0` through `libseat`, enumerates the outputs of the card, sets their modes with atomic commits, presents every frame with VSync page flips and switches the virtual terminal without losing the clients.

The private source tree lives outside this public repository. What follows is the public behavioral contract for Milestone 4.

---

## 1. The Session and the VT

The compositor never opens the devices of the machine as a privileged daemon. `libseat` opens the seat through `seatd` or `systemd-logind` and gives the process the DRM card and the `libinput` devices of its session. The builtin backend is the fallback for a process that already holds the permissions.

When another session takes the seat, the compositor:

1. stops presenting and releases the DRM master;
2. closes the devices of `libinput` but keeps the keymap and the clients alive;
3. resumes on the enable event: it opens the card again, restores the modes and reopens the devices.

A VT switch is available in three ways:

| Path | Behavior |
|---|---|
| `Ctrl+Alt+F1…F12` | The compositor intercepts the binding before the client and asks the seat for the target VT. |
| `aetherctl vt <1…12>` | The same request through the IPC. |
| External VT change | The seat disables the session; the compositor suspends and restores itself. |

The return to the original VT restores the modesetting and the input without restarting the compositor or disconnecting a client.

## 2. The DRM/KMS Backend

The boundary enumerates the connectors, encoders, CRTCs, planes and modes of the card. Every connected connector receives the preferred mode of its EDID (or the highest refresh and resolution when there is no preferred mode), and the core receives an output with its real position, size, refresh rate and scale. The announcement of `wl_output` follows the same geometry.

The presentation uses:

- **double buffering** with two dumb buffers for every output;
- **atomic modesetting** with `DRM_MODE_ATOMIC_NONBLOCK` and `DRM_MODE_PAGE_FLIP_EVENT` when the driver exposes atomic commits;
- a **legacy page flip** (`drmModePageFlip`) with an explicit report in the capabilities when the driver does not expose atomic modesetting.

The page-flip event of every output is the clock of the frame: `wl_surface.frame` callbacks are answered only when the VSync event arrives, not when the buffer is queued. The computation of the layout, the physics and the damage stays in the same `< 2 ms` CPU budget of the previous milestones; the copy of the framebuffer into the scanout buffer and the kernel commit are part of the presentation boundary.

The modes of the compositor are explicit:

```console
$ aether --drm       # owns /dev/dri/card0 through libseat
$ aether --nested    # a window of the host
$ aether --headless  # the framebuffer in memory
```

Without an explicit mode, `aether` starts the DRM backend when the machine has no `DISPLAY` or `WAYLAND_DISPLAY` and `/dev/dri/card0` is available. The nested and headless modes are untouched.

```console
$ aetherctl outputs
{"ok":true,"result":[{"index":0,"x":0,"y":0,"width":1280,"height":800,
                      "refresh":75000,"scale":1,"workspace":0,"active":1}]}
```

## 3. The Arch Linux Package

`packaging/PKGBUILD` installs the sealed release and the Wayland session entry:

| Path | Content |
|---|---|
| `/usr/bin/aether` | The sealed compositor. |
| `/usr/bin/aetherctl` | The client of the IPC. |
| `/usr/lib/libaether_hw.so` | The native boundary (DRM/KMS, `libinput`, `xkbcommon`, `libseat`). |
| `/usr/share/wayland-sessions/aether.desktop` | The session for a display manager (`Exec=aether --drm`). |

The package keeps the sealed binaries intact (`options=('!strip')`). To build it, place the release tarball next to the `PKGBUILD` and run:

```console
$ makepkg -si
```

The runtime dependencies are `libdrm`, `libinput`, `libxkbcommon`, `libx11` and `seatd` (or `systemd-logind`).

## 4. Verification

1. **Unit tests** — the refresh of an output becomes a frame interval, the function keys map to their VT, a VT session waits for the disable and the enable of the seat, three outputs keep their own geometry, and a frame of the presentation stays under `< 2 ms`.
2. **Headless end-to-end** — the DRM backend runs against a fake card with two outputs; the clients receive `wl_keyboard` and `wl_pointer`, the captures show their pixels at the computed coordinates, and `aetherctl vt` accepts `1…12` and refuses the rest.
3. **Bare metal in the guest** — the sealed `aether --drm` runs on the `virtio-gpu` of the Arch Linux guest through `seatd`, owns the card and enumerates the real `Virtual-1` output at its real mode and refresh. A real `foot` and a real client of the protocol render on the scanout. A key injected by the hypervisor reaches `foot` through `libinput` and `xkbcommon`, and the screen captured with `virsh screenshot` changes with the text. `aetherctl vt 2` and `aetherctl vt 1` move the VT and return, and the compositor restores the outputs and the input.
4. **Package** — `makepkg` builds the package inside the guest, `pacman -U` installs the exact sealed binaries and the session entry, and `/usr/bin/aether --drm` starts from the installed package.

The release of the milestone is a sealed and signed `0.5.0` package, verified inside the Arch Linux guest with `sha256sum -c SHA256SUMS` and the headless and nested smoke tests.

## 5. The State Of The Road

| Area | State |
|---|---|
| `libseat` / `seatd` / `systemd-logind` session | Implemented (private tree). |
| VT switch and suspend/restore without losing clients | Implemented (private tree). |
| DRM/KMS enumeration of real outputs and modes | Implemented (private tree). |
| Atomic modesetting with double buffering | Implemented (private tree). |
| Legacy page-flip fallback | Implemented (private tree). |
| VSync page-flip as the frame clock | Implemented (private tree). |
| `--drm` and TTY autodetection | Implemented (private tree). |
| Arch Linux `PKGBUILD` and Wayland session entry | Implemented (private tree). |
| Sealed `0.5.0` release verified on `virtio-gpu` | Implemented (private tree). |
| GBM + EGL/GLES2 GPU composition, blur and session greeter | Milestone 5. |

The next milestone (**M5 — Visual Polish & Session**) adds the cohesive dark default theme, the GPU Dual Kawase blur with a CPU fallback, and the optional `aether-session` / `aether-greeter`.
