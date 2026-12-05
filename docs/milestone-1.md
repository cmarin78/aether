# Milestone 1 — Headless & Nested Wayland Handshake

Milestone 1 turns Aether from a domain core with an IPC socket into a **real Wayland compositor**: it speaks the wire protocol of Wayland over a UNIX domain socket, it maps the windows of real clients into the scrollable strip, and it paints their pixels into a framebuffer that is either shown in a window of the host or captured for the tests.

The private source tree lives outside this public repository. What follows is the public behavioral contract for Milestone 1.

---

## 1. Layers That Came With This Milestone

The hexagonal split of Milestone 0 gains two new members, each with one responsibility:

| Module | Responsibility | Allowed Dependencies |
|---|---|---|
| **Domain Core** | Scrollable strip, workspaces, outputs, focus, spring-damper camera. | None (pure domain). |
| **IPC Layer** | JSON request/response over `$XDG_RUNTIME_DIR/aether.sock`. | Domain Core only. |
| **Protocol Layer** | The wire protocol of Wayland: framing, object registry, event dispatch, shared-memory pools. | Domain Core only (the domain never sees a socket). |
| **Native Hardware Boundary** | The shared-memory mapping, the framebuffer, the window of the host, and the transport of the descriptors of the protocol. | None (OS/hardware only). |

The protocol layer never touches the domain directly: a mapped window becomes a **column** of the strip through the same call the IPC layer uses, so the domain keeps its purity and its `< 2 ms` frame budget.

## 2. The Protocol of Wayland

The compositor serves the protocol on `$XDG_RUNTIME_DIR/wayland-aether-1` and announces it in its log:

```console
$ aether --headless
aether: the socket of Wayland listens at /run/user/1000/wayland-aether-1
aether: WAYLAND_DISPLAY=wayland-aether-1
```

A client of the protocol finds Aether in the registry of the display and binds the globals it needs:

| Global | Version | Purpose |
|---|---|---|
| `wl_compositor` | 4 | Creates the surfaces of the windows. |
| `wl_shm` | 1 | The shared-memory pools of the pixels, with the formats `ARGB8888` and `XRGB8888`. |
| `xdg_wm_base` | 1 | The shell protocol: the surfaces of the windows and their titles. |
| `wl_seat` | 5 | The seat of the input of the compositor. |
| `wl_output` | 3 | The geometry, the mode, and the scale of the screen. |
| `wl_subcompositor` | 1 | The subsurfaces of a window. |
| `wl_data_device_manager` | 3 | The selection of the clipboard. |

The lifecycle of a window follows the protocol of the shell:

1. The client creates a surface and asks the shell for the surface of its window.
2. The compositor answers with a **configure** of the surface (the serial that the client answers with) and a **configure** of the window (the size and the states of it).
3. The client answers with the serial (`ack_configure`) and attaches a buffer of a shared-memory pool to the surface.
4. The compositor maps the window: it becomes a **column** of the strip and the pixels of the client are painted in the frame of the compositor.

The compositor delivers the file descriptors of the pools with `SCM_RIGHTS`, exactly like every other implementation of the protocol; a client that sends the descriptor of a pool in a message of its own is served as well.

## 3. The Windows In The Strip

Every mapped window is a column of the scrollable strip, and the state of the compositor tells which window is where:

```console
$ aetherctl layout
{"ok":true,"result":{…,"columns":[{"index":0,"x":24,"y":0,"width":512,"weight":0}],
 "surfaces":[{"id":17,"column":0,"title":"foot"}]}}
```

The `surfaces` list holds the windows of the clients that are connected: the identifier of the surface, the column of the strip that carries it, and the title of the window. A client that leaves takes its window away from the strip.

## 4. The Two Modes Of Presentation

### Headless (`aether --headless`)

The compositor paints into a shared-memory framebuffer that nobody sees, and writes the capture of a frame with `--capture`:

```console
$ aether --headless --capture frame.ppm --width 320 --height 240 &
$ aetherctl layout
$ od -An -tu1 -j $((15 + 24 * 3)) -N 3 frame.ppm
 220  40  40
```

The three bytes are the pixel of the window of a client that draws in red: the capture holds **real pixels of a real client**, not a placeholder.

### Nested (`aether --nested`)

The compositor opens a window on the screen of the host and shows the same framebuffer in it, so Aether runs inside an existing desktop session without touching it. The window is a plain X11 window, and the host keeps its own session.

## 5. Real Clients

The milestone is verified with clients that know nothing of Aether:

- A **terminal** (`foot`) opens its window, draws its glyphs in the shared memory of the pool and the compositor paints them in its frame. The capture of a frame holds the glyphs of the terminal and the colour of its background.
- A **client of the protocol that ships with Aether** (`aether-probe`) opens a window of a known colour, so the tests can look for its pixels in the frame.

The test that lives with the milestone runs the compositor, raises a client, and looks at the frame it captures: the pixels of the client must be at the place that the strip gives to its window, and the background of the compositor must be everywhere else.

## 6. Sealed Releases

The release package of this milestone carries the sealed and signed binaries of the daemon, of the client of the IPC and of the client of the protocol, the library of the native boundary and the manifest of the digests:

```console
$ sha256sum -c SHA256SUMS
aether: OK
aetherctl: OK
aether-probe: OK
libaether_hw.so: OK
```

The seal of every binary is verified before the package leaves the tree, and the packages of the milestone are verified inside the Arch Linux guest of the virtual machine: the headless mode with a client of the protocol, and the nested mode with a real terminal.

## 7. The State Of The Road

| Area | State |
|---|---|
| Wire protocol of Wayland (`wl_display`, `wl_registry`, `wl_compositor`, `wl_surface`, `wl_shm`, `wl_shm_pool`, `wl_buffer`, `xdg_wm_base`, `xdg_surface`, `xdg_toplevel`, `wl_seat`, `wl_output`, `wl_subcompositor`) | Implemented (private tree). |
| Windows of real clients in the scrollable strip | Implemented (private tree). |
| Headless mode with a capture of a frame | Implemented (private tree). |
| Nested mode with a window on the screen of the host | Implemented (private tree). |
| Input, keymaps and multi-monitor | Milestone 3. |
| Atomic modesetting and page-flip on bare metal | Milestone 4. |

The next milestone (**M2 — Scrollable Tiling & Spring Physics**) adds the infinite scroll of the strip, the optional split of the columns, the animations of the camera and of the resizes, the keybinds and the window rules.
