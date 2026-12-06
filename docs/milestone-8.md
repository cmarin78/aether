# Milestone 8 — Native Bar Widgets, Interactive Calendar & Configurable Workspaces

Aether 0.9.0 turns the optional bar into a daily-driver surface. Five
workspaces are created at startup, the top bar can be driven with the
pointer as well as the keyboard, and the clock opens a dark monthly
calendar in the overlay layer.

## 1. Workspaces

The typed `[workspaces]` section owns the number of workspaces:

```toml
[workspaces]
count = 5
```

Five empty workspaces are created on the active output at startup. The
number is applied again on `aetherctl reload`; workspaces that already
hold columns are never destroyed by a smaller count.

The default keyboard bindings are scalable with the count:

| Binding | Action |
|---|---|
| `Super+1` … `Super+9` | switch to workspace 1…9 |
| `Super+Shift+1` … `Super+Shift+9` | move the focused column to workspace 1…9 |

The bar receives the live workspace list from `aetherctl workspaces` and
shows the active, occupied and empty states with distinct contrast.

## 2. Pointer Routing

The compositor routes `wl_pointer` events to the top and overlay layer
surfaces before the strip. The hit test is geometric and follows the
layer z-order: an overlay surface wins over a top surface, and a top
surface wins over the windows. Enter, leave, motion, button, axis and
frame are delivered to the layer client with local coordinates.

`aether-bar` binds `wl_seat` and `wl_pointer` itself. A left click on a
workspace indicator sends `aetherctl workspace <id>`; a click on the
clock toggles the calendar. These paths are exercised by the headless
pointer E2E test and on the real `aether-arch` session.

## 3. Telemetry

The bar reads the kernel files directly and never asks the compositor
for telemetry:

- **CPU** — the total and idle deltas of `/proc/stat`.
- **Memory** — `MemTotal` and `MemAvailable` of `/proc/meminfo`.
- **Network** — the active interface of `/proc/net/dev`, its RX/TX
  counters and the link state under `/sys/class/net`.

The typed `[bar]` section controls the widgets and the refresh interval:

```toml
[bar]
workspace_style = "dots"   # or "numbers"
show_cpu = true
show_memory = true
show_network = true
show_clock = true
interval_ms = 1000
```

The bar rereads the configuration while it runs, so `aetherctl reload`
changes the widgets without restarting the session.

## 4. Calendar

The clock is a hit target on the top bar. A left click opens a second
layer surface on `zwlr_layer_shell_v1` in the `overlay` layer, anchored
to the top-right corner under the bar. It uses the same dark palette,
the accent `#7aa2f7`, rounded corners and the GPU blur path of the
compositor. The same click closes it; `Esc`, the `<` and `>` buttons and
the left/right keys navigate or dismiss it.

The calendar math is pure domain code: leap years, month lengths, the
weekday of the first day and the month navigation are unit-tested,
including 2024, 2023, 2000 and the December/January boundary. Today is
highlighted only in the current month.

## 5. Verification

| Check | Result |
|---|---|
| Suite | 17 test files, 0 failed; frame-budget assertions under 2 ms |
| Workspaces | 5 created by default; `count=7` reload reaches 7 |
| Key bindings | `Super+2` selects workspace 2; `Super+Shift+5` moves to 5 |
| Pointer | Clicking the third indicator selects workspace 3; overlay calendar wins the hit test |
| Bar widget | CPU/MEM/NET/clock visible; numbers and dots styles parsed and rendered |
| Calendar | Opens, previous/next month by click and key, closes by clock and `Esc` |
| Package | `makepkg -Cf`, `pacman -U`, checksums and installed hashes identical |
| GPU | `renderer:"gles2"`, `blur_active:true`, `aether-arch` virtio-gpu |

| Frame | Path |
|---|---|
| Five workspace states, CPU/MEM/NET and the clock in the bar | `assets/screenshots/bar-widgets-workspaces.png` |
| Monthly calendar in the blurred overlay above a terminal session | `assets/screenshots/calendar-popup.png` |

## 6. State Of The Road

| Area | State |
|---|---|
| `[workspaces] count`, startup initialization and reload | Implemented (private tree). |
| Scalable `Super+N` and `Super+Shift+N` bindings | Implemented (private tree). |
| `[bar]` typed toggles, style and interval | Implemented (private tree). |
| `/proc/stat`, `/proc/meminfo`, `/proc/net/dev` parsers | Implemented (private tree). |
| Top/overlay pointer routing and hit testing | Implemented (private tree). |
| Interactive dots/numbers workspace indicator | Implemented (private tree). |
| Overlay calendar, month navigation, today and Esc | Implemented (private tree). |
| Arch package and live GPU screenshots | Implemented (private tree). |
| Tooltips, per-widget themes and a second calendar timezone | Later milestones. |
