# Milestone 5 — Visual Polish, GPU Blur & Session Experience

Milestone 5 gives Aether its visual language and its session. The compositor renders the scene through GBM + EGL/GLES2 with a Dual Kawase blur, the appearance is typed and reloadable, and the optional session manager and greeter are separate binaries that never enter the render loop.

The private source tree lives outside this public repository. What follows is the public behavioral contract for Milestone 5.

---

## 1. The Appearance

The default theme is dark, calm and translucent. The `[appearance]` section is typed:

```toml
[appearance]
background = #0a0b10
border = #343a4a
accent = #7aa2f7
radius = 18
border_width = 2
opacity = 0.96
blur = true
```

| Key | Default | Meaning |
|---|---|---|
| `background` | `#101018` | The color of the frame behind the strip. |
| `border` | `#363a4a` | The subtle border of an inactive window. |
| `accent` | `#7aa2f7` | The border of the focused window. |
| `radius` | `14` | The radius of the rounded corners, in pixels. |
| `border_width` | `2` | The width of the border, in pixels. |
| `opacity` | `0.94` | The opacity of the windows. |
| `blur` | `true` | The Dual Kawase blur behind translucent windows. |

A `[window_rule]` can override `opacity` and `radius` for the windows that match its `app_id` or `title`:

```toml
[window_rule]
title = aether-greeter
opacity = 0.96
radius = 18
```

The live state is inspected with `aetherctl appearance`:

```console
$ aetherctl appearance
{"ok":true,"result":{"renderer":"gles2","blur_active":true,
 "blur_configured":true,"background":[10,11,16],
 "border":[52,58,74],"accent":[122,162,247],
 "radius":18,"border_width":2,"opacity":0.96}}
```

`aetherctl reload` reads the file again; the theme, the blur switch and the rules change in the next frame without restarting the compositor.

## 2. The GPU Renderer

When the DRM card exposes GBM and EGL/GLES2, the presentation boundary owns a GPU renderer:

- the compositor frame is uploaded as a texture;
- the Dual Kawase chain runs three downsampled passes and one linear upscale over a dark gradient, entirely on the GPU;
- the blurred gradient is sampled only inside the rounded-corner SDF of a translucent window: the blur never draws outside the window, and the sharp gradient remains outside it;
- every window is drawn with a rounded-corner mask, a border (accent when focused, subtle otherwise) and its opacity; the dark parts of a terminal reveal more of the blurred backdrop while the text stays crisp;
- the page-flip event of the DRM backend remains the clock of the frame callbacks.

The CPU keeps the solid path. Headless mode, a machine without acceleration, or a failed EGL context reports:

```json
{"renderer":"shm","blur_active":false}
```

The capable path reports:

```json
{"renderer":"gles2","blur_active":true}
```

The layout, the physics and the damage stay within the `< 2 ms` per-frame budget; the blur and the shader work live in the native boundary.

## 3. The Session and the Greeter

Two sibling binaries, installed by the package and completely optional:

| Binary | Responsibility |
|---|---|
| `aether-session` | Exports `WAYLAND_DISPLAY` and `XDG_CURRENT_DESKTOP=Aether`, imports them into the user manager and the bus, runs the autostart file, supervises the compositor, forwards the signals and locks the session with `SIGUSR1`. |
| `aether-greeter` | The dark login surface. It is a client of the compositor, draws the title, the `Username` and `Password` labels and the `Sign in` button with a native bitmap font, and receives the same rounded corners, border and blur as every window. When it is started by `greetd`, it reads `GREETD_SOCK` and creates the session through the greetd IPC. |

Either one can be replaced: a display manager such as `sddm` or `ly`, `tuigreet` or a script can start `aether --drm` directly. The package installs the session entry:

```ini
[Desktop Entry]
Name=Aether
Exec=aether-session
Type=Application
DesktopNames=aether
```

## 4. The Live Screenshots

The verification runs on the `aether-arch` guest with the `virtio-gpu` linked to the AMD render node of the host (`/dev/dri/renderD129`, `accel3d=yes`, EGL `gl enable=yes`). The guest reports the hardware path:

```console
$ eglinfo | grep "renderer"
OpenGL ES profile renderer: virgl (AMD Radeon Graphics ...)
```

The frames are captured live from the GPU readback of the compositor inside the guest and converted to PNG; QEMU's SPICE GL display does not expose a 2D surface to `virsh screenshot`, so the readback is the lossless capture of the same scanout.

| Frame | Path |
|---|---|
| The greeter with the dark card, the fields and the accent button | `assets/screenshots/greeter.png` |
| Two terminals and a client of the protocol with the focused accent, the inactive borders, the rounded corners and the blur | `assets/screenshots/session-blur.png` |

## 5. Verification

1. **Unit tests** — the appearance defaults, the typed section, the color parser, the window-rule overrides and the per-frame budget.
2. **End-to-end** — the headless compositor reports `renderer:"shm"` and `blur_active:false`, the `aetherctl appearance` state matches the file and `aetherctl reload` replaces the radius and the opacity in live.
3. **GPU guest** — the sealed `aether --drm` on the virgl card reports `renderer:"gles2"` and `blur_active:true`; the greeter and a session with two `foot` terminals and `aether-probe` render with the dark theme, the focus accent, the rounded corners and the blur.
4. **Session manager** — `aether-session` exports `WAYLAND_DISPLAY` and `XDG_CURRENT_DESKTOP=Aether`, runs the autostart command and stops the compositor on logout.
5. **Package** — `makepkg` and `pacman -U` install the sealed `aether`, `aetherctl`, `aether-greeter`, `aether-session`, `libaether_hw.so` and the session entry; `sha256sum -c SHA256SUMS` verifies the release inside the guest.

The release of the milestone is the sealed and signed `0.6.0` package.

## 6. The State Of The Road

| Area | State |
|---|---|
| Typed dark appearance, live reload and `aetherctl appearance` | Implemented (private tree). |
| Rounded corners, borders, focus accent and transparency | Implemented (private tree). |
| GBM + EGL/GLES2 renderer and Dual Kawase blur | Implemented (private tree). |
| Solid SHM fallback with explicit renderer and blur state | Implemented (private tree). |
| `aether-session` supervisor and autostart | Implemented (private tree). |
| `aether-greeter` dark login surface and greetd IPC hook | Implemented (private tree). |
| Arch package with the session and the greeter | Implemented (private tree). |
| Hardware `virtio-gpu` verification and live captures | Implemented (private tree). |
| GPU compositing of the client buffers directly, Vulkan and the decoupled greeter themes | Later milestones. |
