# Milestone 2 — Scrollable Tiling & Spring Physics

Milestone 2 turns the strip of windows of Milestone 1 into a living surface: the columns scroll without an end, a column can hold several windows in an optional BSP split, the camera and every resize glide on a spring-damper integrator, and the layout is driven by a typed configuration, a key-binding engine and declarative window rules.

The private source tree lives outside this public repository. What follows is the public behavioral contract for Milestone 2.

---

## 1. The Infinitely Scrollable Strip

The strip is a horizontal row of **columns**. Each column is either a ratio of the usable viewport (a weight) or a fixed width in pixels; columns are separated by the gap and the strip is padded at both ends.

- **Focus** moves left and right across the columns and up and down across the panes of the focused column.
- **Move** swaps the focused column with its neighbour, or the focused pane with the pane above or below it, without losing the windows.
- **Width presets** set the focused column to one third, one half, two thirds or the full usable width.
- **Interactive resize** changes the weight of the column, or the ratio of the focused split, frame by frame.
- **Scroll** moves the camera over the strip without moving the focus. The camera follows the focused column when it leaves the padded viewport; the camera is not clamped, so a short strip still scrolls like an infinite one.

The geometry of the state is exposed by the IPC:

```console
$ aetherctl panes
{"ok":true,"workspace":0,"camera":40,"camera_target":40,"columns":1,
 "p0_surface":1000006,"p0_column":0,"p0_pane":0,"p0_x":24,"p0_y":0,
 "p0_width":216,"p0_height":206,"p0_target_width":216,"p0_target_height":206,
 "p1_surface":2000006,"p1_column":0,"p1_pane":1,"p1_x":24,"p1_y":222,
 "p1_width":216,"p1_height":138,"p1_target_width":216,"p1_target_height":138,
 "count":2}
```

Every value is a screen coordinate or a target coordinate: the current values are the ones of the frame that the compositor paints.

## 2. The Optional BSP Split

A column starts with one window. Splitting the column takes the panes of the column on its right and shares them in the focused column: the two windows become the two halves of a vertical or horizontal split. A column without a neighbour arms itself for the next window that maps.

The split is a real BSP tree, not a fixed pair:

```
column
└── split (vertical)
    ├── pane 0
    └── split (horizontal)
        ├── pane 1
        └── pane 2
```

The tree of a column holds up to four panes. The ratio of the two halves is animated and can be set by the IPC. The windows keep their identity when the column moves, resizes or is split.

## 3. Real Client Reconfiguration

When the size of the pane of a window changes, the compositor sends the shell a new `xdg_toplevel.configure` with the size of the pane and the matching `xdg_surface.configure` with its serial. The client answers with `ack_configure` and draws its buffer in the new size; the compositor paints that buffer in the pane of the frame. The same path runs for the initial map, for a split, for a resize preset and for the interactive resize.

The compositor keeps a single configure in flight per window: it does not flood a client with serials while the spring is still moving.

## 4. Spring-Damper Physics

The camera, the columns and the split ratios are driven by a spring-damper integrator in pixels and milliseconds:

```
a  = k·(target − x) − c·v
v += a·dt
x += v·dt
```

The integrator is stepped once per frame with the measured `dt`, clamped to the frame of a 60–240 Hz display. A spring that is within a fraction of a pixel of its target and almost at rest snaps to the target, so the final geometry is exact and the tests compare whole numbers.

The layout, the springs and the damage tracking are pure domain computation: the compositor paints a frame only when the frame changed. A static screen costs nothing; a moving camera or a resize repaints the frame that changed.

## 5. Typed Configuration, Keybinds and Window Rules

The configuration is a small declarative text with typed sections. Every value is parsed, validated and applied to the domain; a missing file means the defaults of the compositor.

```toml
[layout]
gaps = 16
padding = 24
default_width = 0.5
preset_third = 0.333333
preset_half = 0.5
preset_two_thirds = 0.666667
scroll_step = 160

[spring]
stiffness = 0.0009
damping = 0.09
resize_stiffness = 0.0011
resize_damping = 0.10

[keybind]
mods = Mod
key = h
action = focus_left

[keybind]
mods = Mod,Shift
key = l
action = move_right

[window_rule]
app_id = org.example.Terminal
title = *
width = 0.6
split = vertical
workspace = 1
```

### Keybinds

A binding matches a key and an exact set of modifiers (`Mod`, `Shift`, `Ctrl`, `Alt`). `Mod` is the modifier of the window manager. The default bindings cover focus, move, resize, presets, split, scroll and reload.

The engine is driven by two sources with the same path:

- the keyboard of the host in `aether --nested`;
- a synthetic key over the IPC in `aether --headless`:

```console
$ aetherctl key h mod
{"ok":true,"result":{"action":"focus_left"}}
```

### Window rules

A rule matches the `app_id` and the `title` of a window (with `*` and `?` wildcards) and decides its initial width, its split and the workspace it opens in. The first matching rule wins; a rule without a width keeps the default width of the configuration.

## 6. `aetherctl` — The Live Surface

The client of the IPC grows into the operator of the layout:

| Command | Effect |
|---|---|
| `aetherctl ping` / `version` | Liveness and version (`0.3.0`, protocol 2). |
| `aetherctl layout` | The full state: columns, panes, camera, damage and windows. |
| `aetherctl focused` | The focused pane, flat: column, pane, window, rect and camera. |
| `aetherctl panes` | Every pane of the workspace, flat: geometry and target geometry. |
| `aetherctl focus <left\|right\|up\|down\|next\|prev\|INDEX>` | Moves the focus. |
| `aetherctl move <left\|right\|up\|down>` | Reorders the column or the pane. |
| `aetherctl resize <DELTA>` | Resizes the column weight or the split ratio. |
| `aetherctl resize preset <third\|half\|two-thirds\|full>` | Applies a width preset. |
| `aetherctl resize width <VALUE>` | Sets a ratio (`≤ 1`) or a fixed width in pixels. |
| `aetherctl split <vertical\|horizontal> [RATIO]` | Splits the focused column. |
| `aetherctl scroll <DELTA>` / `scroll <left\|right>` / `scroll to <PX>` | Pans the camera. |
| `aetherctl key <KEY> [MODS]` | Presses a synthetic key through the binding engine. |
| `aetherctl reload` | Reads the configuration again and applies it. |
| `aetherctl rules` / `keybinds` / `config` | Inspects the parsed configuration. |

Every answer is a single-line JSON object with an `ok` boolean.

## 7. Verification

The milestone is verified in three places that share the same domain:

1. **Headless domain tests** — the infinite strip, the BSP geometry, the spring convergence, the configuration parser, the key-binding matcher, the window-rule matcher and a frame benchmark of a full strip with four panes per column. The benchmark asserts the `< 2 ms` CPU budget per frame.
2. **Headless visual regression** — the compositor runs with several clients of the protocol in two colours. The test drives `focus`, `split`, `resize` and `scroll` over the IPC and reads the captured frame: the pixels of each client must sit at the coordinates that the strip computed, and the background must be everywhere else. When the machine has a terminal that speaks the protocol, it also opens a real terminal in the strip and checks that its pane is painted.
3. **Nested with real clients** — `aether --nested` runs inside the desktop of the host with real terminal clients, the keys of the host drive the bindings, and the camera, the split and the resize are exercised live.

The release of the milestone is a sealed and signed `0.3.0` package (`aether`, `aetherctl`, `aether-probe`, `libaether_hw.so`, `SHA256SUMS`), verified inside the Arch Linux guest of the virtual machine: the headless smoke test with a client of the protocol and the nested smoke test with a real terminal.

## 8. The State Of The Road

| Area | State |
|---|---|
| Infinite scrollable strip, focus, move, presets and interactive resize | Implemented (private tree). |
| Optional BSP split inside a column | Implemented (private tree). |
| Real client reconfiguration (`xdg_toplevel.configure` + `xdg_surface.configure`) | Implemented (private tree). |
| Spring-damper camera, column and split physics | Implemented (private tree). |
| Typed configuration, key binds and window rules | Implemented (private tree). |
| `aetherctl` live layout and inspection | Implemented (private tree). |
| Sealed `0.3.0` release and Arch Linux guest verification | Implemented (private tree). |
| `libinput` + `xkbcommon` keymaps, dynamic workspaces and multi-output | Milestone 3. |
| Atomic modesetting and page-flip on bare metal | Milestone 4. |

The next milestone (**M3 — Input, Workspaces & Multi-Monitor**) adds the kernel input devices and keymaps, dynamic workspaces, live IPC event subscriptions and the geometry of several outputs.
