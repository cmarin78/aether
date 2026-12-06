# Milestone 7 — Zero-Copy GPU Clients, Screencopy & XWayland

Aether 0.8.0 closes the gap between the composited scene and the clients
that produce it. A GPU client can hand a DMA-BUF to the compositor and have
it sampled directly by EGL/GLES2; a native screencopy client can read the
composited frame without CPU copies; and a real X11 application can run
through XWayland as another column of the scrollable strip.

## 1. Contract

- `zwp_linux_dmabuf_v1` version 3 is advertised with `ARGB8888` and
  `XRGB8888`; the modifier list is queried from the real EGL/GBM device
  (`eglQueryDmaBufModifiersEXT`) and the linear modifier remains the
  safe fallback when no renderer is active. Buffers arrive
  through `SCM_RIGHTS`, are imported with
  `eglCreateImageKHR(EGL_LINUX_DMA_BUF_EXT)` and are sampled through
  `glEGLImageTargetTexture2DOES`. The SDF corners, the border and the Dual
  Kawase blur apply to the imported texture without a CPU copy.
- `zwlr_screencopy_manager_v1` implements `capture_output` and
  `capture_output_region`, writes the composited frame into the `wl_shm`
  buffer of the client and emits `buffer`, `flags`, and `ready` or
  `failed`. With the overlay flag the software cursor is painted into the
  captured frame and `flags` reports it. The renderer can be `gles2` or
  `shm`.
- `[xwayland] enabled` is a typed boolean, enabled by default. The
  compositor starts `Xwayland -rootless` on demand, exports `DISPLAY=:N`,
  and runs the small `aether-xwm` bridge that redirects X11 windows and
  maps them into the strip. With `xorg-xwayland` absent the switch has no
  effect on native Wayland clients.
- `renderer` and `dmabuf_imports` are exposed by `aetherctl appearance`;
  the fallback to `wl_shm` is the normal path of `--headless` and of a
  host without a render node.

## 2. Zero-Copy Path

The registry advertises the real formats of the device. A client creates a
`zwp_linux_buffer_params_v1`, adds each plane's DMA-BUF descriptor with
`add`, and calls `create` or `create_immed`. The compositor duplicates the
descriptors, imports the image once per buffer, and keeps the imported
texture alive for the life of the buffer. It does not map the buffer into
the CPU address space and does not copy it into the framebuffer.

The software path is unchanged: when the renderer is `shm`, the same client
may fall back to `wl_shm`; a DMA-BUF that is not importable fails cleanly
and the compositor continues.

## 3. Native Screencopy

`capture_output` and `capture_output_region` allocate the offscreen
composition for the requested rectangle, copy it into the client's pool and
send `ready`. The implementation also serves `--headless`, so the same
`grim` invocation works against the in-memory output and against the
DRM/KMS scanout.

`grim` is a first-class client of this path: a full output and a region are
both valid PNG captures. The screenshots of this milestone were taken with
`grim` against the installed package, not with a host-side window grab.

## 4. XWayland

The compositor starts `Xwayland` lazily in rootless mode with the SHM
backend and starts `aether-xwm` as its window-manager bridge. The bridge
selects `SubstructureRedirect` and redirects the root window through the
Composite extension; Xwayland then creates a `wl_surface` for every
top-level X11 window and the compositor maps it as an ordinary column. The
focus, the resize, the border, the corners and the blur belong to the same
path as a native Wayland client.

X11 text selection travels from X11 to Wayland through Xwayland. The
reverse direction is provided by the optional `wl-paste`/`xclip` bridge
started by `aether-session` when both tools are installed. Neither tool is
a hard dependency: without them X11 applications still render and receive
focus.

## 5. Verification

The suite is 15 test files, 0 failed, with the frame-budget assertion under
2 ms. The new E2E test starts a headless compositor and captures the full
output and a region with `grim`, then checks the PPM pixels of the green
client.

| Check | Result |
|---|---|
| Zero-copy import | `dmabuf_imports` reaches 57 in the final GPU run; `renderer:"gles2"`, `blur_active:true`. |
| Native screencopy | Full-output and region PNGs produced by `grim` on the installed package. |
| X11 client | Real `xeyes` through XWayland, focused as a strip column with the accent border. |
| X11 manager | `Xwayland -rootless` and `aether-xwm` started by the compositor; the X11 surface is redirected, mapped, focused and removed from the strip when the client closes. |
| Package | `makepkg -Cf`, `pacman -U`, `sha256sum -c SHA256SUMS`; installed hashes equal the release hashes. |
| Suite | 15 test files, 0 failed. |

| Frame | Path |
|---|---|
| A real `foot` and a zero-copy DMA-BUF client, below the exclusive bar | `assets/screenshots/dmabuf-gpu-client.png` |
| A real X11 client through XWayland in the strip, captured by `grim` | `assets/screenshots/xwayland-and-screencopy.png` |

## 6. State Of The Road

| Area | State |
|---|---|
| `zwp_linux_dmabuf_v1` formats, device modifiers, descriptors and EGL import | Implemented (private tree). |
| `wl_shm` fallback and renderer reporting | Implemented (private tree). |
| `zwlr_screencopy_manager_v1` output, region and cursor-overlay flag | Implemented (private tree). |
| `grim` capture on the real GPU output | Implemented (private tree). |
| Lazy XWayland, `DISPLAY`, XWM bridge and strip mapping | Implemented (private tree). |
| X11 clipboard bridge | Implemented (private tree; optional `wl-clipboard`/`xclip`). |
| Arch package with `aether-xwm` and the XWayland optional dependency | Implemented (private tree). |
| Hardware virtio-gpu verification and live captures | Implemented (private tree). |
| X11 DnD and the full X11 ICCCM set | Later milestones. |
