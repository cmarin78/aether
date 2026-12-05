# Milestone 6 — Desktop Shell Protocols & Daily-Driver UX

Milestone 6 turns Aether from a tiling surface into a desktop. The compositor speaks the shell protocols that real panels, launchers, toolkits and lock clients use, and it ships a small set of optional companions that share its dark theme and its GPU blur.

The private source tree lives outside this public repository. What follows is the public behavioral contract for Milestone 6.

---

## 1. Desktop Shell Protocols

### Layer shell

Aether implements `zwlr_layer_shell_v1` with all four layers:

| Layer | Use |
|---|---|
| `background` | Wallpapers and background widgets. |
| `bottom` | Widgets that sit above the background but below the strip. |
| `top` | Status bars and panels. |
| `overlay` | Launchers, menus and modal surfaces. |

A layer surface declares its anchors (`top`, `bottom`, `left`, `right`), its margins, its size and its `keyboard_interactivity`. A top bar with both horizontal anchors stretches across the output; a launcher with no anchor is centred.

An **exclusive zone** reserves an edge of the output. The compositor subtracts the zone and the configured padding from the usable strip, so a bar and the windows can never occupy the same rows. For example, a `34` px top bar on a `1280x800` output reports:

```json
{"viewport":{"width":1280,"height":766},"insets":{"top":34,"right":0,"bottom":0,"left":0}}
```

The layer surfaces with exclusive keyboard interactivity receive `wl_keyboard` events before the strip. Releasing or destroying the surface restores the previous focus and the full usable area.

### Server-side decorations

`zxdg_decoration_manager_v1` is negotiated for every `xdg_toplevel`. The compositor always configures **server-side decorations** (`mode = 2`). Toolkits that asked for client-side decorations suppress their own title bars, so Aether never shows a duplicated header.

### Clipboard

`wl_data_device_manager`, `wl_data_device`, `wl_data_source` and `wl_data_offer` are implemented with real descriptor passing:

1. a source client advertises MIME types with `wl_data_source.offer`;
2. the owner sets the selection on its `wl_data_device`;
3. the compositor creates a `wl_data_offer` at every other data device and sends the MIME list;
4. the receiving client asks for a MIME type and passes its write descriptor with `wl_data_offer.receive`;
5. the compositor forwards `wl_data_source.send` with the descriptor to the owner; the owner writes the bytes, and the reader receives them.

The bytes never pass through the layout or the render loop. The descriptor travels through `SCM_RIGHTS`.

### Session lock

`ext_session_lock_v1` gives Aether a secure lock surface:

- the lock client creates one `ext_session_lock_surface_v1` per output;
- the compositor hides every session window and layer surface;
- keyboard and pointer input are redirected exclusively to the lock client;
- `unlock_and_destroy` restores the session and the previous focus.

The lock client can be a native Aether companion or any compatible lock utility installed by the user.

---

## 2. Companion Tools

The tools are separate Wayland clients. No companion is part of the compositor render loop, and each one can be replaced by an existing desktop tool.

| Binary | Role |
|---|---|
| `aether-bar` | A native `zwlr_layer_shell_v1` bar in the `top` layer with a `34` px exclusive zone. It shows the workspace strip, the focused window title, the layout focus and the clock. Its labels are repainted from the live `aetherctl subscribe` stream and the IPC state. |
| `aether-launcher` | An `overlay` layer with exclusive keyboard interactivity. It indexes `.desktop` files from `/usr/share/applications` and `~/.local/share/applications`, filters as the user types and launches the first match with Enter. |
| `aether-lock` | An `ext_session_lock_v1` client with the dark card, a password field and clear unlock. It can be started by `aether-session` on `SIGUSR1`, by `aetherctl lock`, or by a keybinding that runs the same command. |

`aether-bar`, `aether-launcher` and `aether-lock` use the same `#101018` dark surface, `#7aa2f7` accent, rounded corners and GPU Dual Kawase backdrop as the session.

The compositor remains usable without them: `waybar`, `fuzzel`, `swaylock` or any other layer-shell, `ext-session-lock-v1` client can be installed instead.

---

## 3. Layout and Frame Budget

Layer geometry belongs to the protocol layer; the strip remains in the pure domain. The exclusive zones are four numbers, and the layout recomputes the usable width and height before the columns are placed:

```
usable_width  = output_width  - 2 * padding - inset_left - inset_right
usable_height = output_height - 2 * padding - inset_top  - inset_bottom
```

A window can never overlap a top bar. The layer surfaces themselves are composited in `background`, `bottom`, `top` and `overlay` order; the strip is painted between `bottom` and `top`.

The per-frame CPU budget stays below **2 ms** for the layout, the protocol bookkeeping and the damage pass. The GPU owns the blur and the presentation.

---

## 4. Live Verification

The verification runs on the `aether-arch` guest with the `virtio-gpu` linked to the hardware render node (`accel3d=yes`, `gl enable=yes`). The installed package is used, not the build tree.

| Check | Result |
|---|---|
| Layer shell exclusive zone | A `top` bar reserves `34` px; the viewport becomes `1280x766`; no window overlaps the bar. |
| Decoration negotiation | The decoration client receives `configure(server_side)`; mode `2`. |
| Clipboard | Two independent clients; a `text/plain;charset=utf-8` payload crosses through a descriptor and arrives intact. |
| Session lock | The lock covers the session, hides its windows, receives all input and restores the session on unlock. |
| GPU path | `renderer:"gles2"`, `blur_active:true` on virgl. |
| Package | `makepkg -Cf`, `pacman -U`, `sha256sum -c SHA256SUMS`; installed hashes equal the release hashes. |

The live captures are:

| Frame | Path |
|---|---|
| Two real terminals below the exclusive bar, with the focused accent and the blurred backdrop | `assets/screenshots/desktop-bar-launcher.png` |
| The launcher overlay filtering the installed applications by typing | `assets/screenshots/launcher-overlay.png` |
| The session lock hiding the session under the dark card | `assets/screenshots/lock-screen.png` |
| The same session restored after the unlock | `assets/screenshots/unlock-restored.png` |

The bar, the launcher and the lock client are inspected visually for symmetric padding, crisp bitmap typography, contained blur and rounded corners.

---

## 5. State Of The Road

| Area | State |
|---|---|
| `zwlr_layer_shell_v1` layers, anchors, margins, keyboard interactivity and exclusive zones | Implemented (private tree). |
| `zxdg_decoration_manager_v1` with server-side decorations by default | Implemented (private tree). |
| Real clipboard transfer with descriptor passing | Implemented (private tree). |
| `ext-session-lock-v1` with hidden session and exclusive input | Implemented (private tree). |
| `aether-bar`, `aether-launcher` and `aether-lock` | Implemented (private tree). |
| Headless protocol and visual tests | Implemented (private tree). |
| Arch package with the shell tools | Implemented (private tree). |
| Hardware virtio-gpu verification and live captures | Implemented (private tree). |
| Drag and drop, xdg-activation, portals and the full protocol set of a daily driver | Later milestones. |
