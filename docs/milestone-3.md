# Milestone 3 — Input, Workspaces & Multi-Monitor

Milestone 3 gives the compositor the seat of the machine and the room for more than one screen. The keyboard and the pointer are read from the kernel, translated into the protocol of Wayland and delivered to the focused client; the workspaces are created, renamed, moved and cleaned in live; several outputs have their own geometry, refresh, scale and workspace; and a request/response protocol grows a line-delimited stream of events for bars and launchers.

The private source tree lives outside this public repository. What follows is the public behavioral contract for Milestone 3.

---

## 1. The Seat

The compositor owns one seat (`seat0`). The keyboard of the seat is built on **xkbcommon**: the rules, the model, the layout and the variant of the configuration produce the keymap, and the state of the modifiers, the group and the symbol of every key live in the same object. The pointer and the keyboard devices are read through **libinput**; the window of the nested mode feeds the same queue, and the synthetic events of the IPC enter through the same path.

The keymap travels to the client as a **memfd** with `wl_keyboard.keymap` in the `xkb_v1` format. The events of the keyboard follow the protocol:

| Event | Payload |
|---|---|
| `keymap` | The format `xkb_v1`, the size of the keymap and the descriptor of the `memfd`. |
| `enter` | The serial, the surface and the keys that are held. |
| `leave` | The serial and the surface. |
| `key` | The serial, the time, the evdev code and the state (`pressed` / `released`). |
| `modifiers` | The serial, the depressed, the latched and the locked masks and the group. |
| `repeat_info` | The rate and the delay of the repeat. |

The pointer of the seat delivers `enter`, `leave`, `motion`, `button`, `axis` and `frame` to the client of the focused window, with the coordinates of the window.

**The bindings of the compositor come first.** A key that matches a binding of the configuration runs the action and never reaches the client; the release of that key is swallowed with it. The rest of the keys travel to the focused client with their real evdev code, so a terminal receives the text that the user typed.

```console
$ aetherctl key a
{"ok":true,"result":{"action":""}}
```

## 2. Dynamic Workspaces

Every output owns a set of workspaces. A workspace has a name, an order of columns and its own camera. Workspaces are created on demand, switched, renamed, moved to another output and cleaned when they lose their last window; an output always keeps at least one.

```console
$ aetherctl workspaces
{"ok":true,"result":[{"id":0,"name":"1","output":0,"columns":2,"focus":1,"active":1,"visible":1},
                     {"id":1,"name":"code","output":1,"columns":0,"focus":0,"active":1,"visible":1}]}
```

| Command | Effect |
|---|---|
| `aetherctl workspace <id\|name>` | Switches to the workspace. |
| `aetherctl workspace next` / `prev` | Walks the workspaces of the active output. |
| `aetherctl workspace create [name]` | Creates a workspace on the active output and switches to it. |
| `aetherctl workspace close <id\|name>` | Removes an empty workspace that is not the last of its output. |
| `aetherctl workspace rename <id\|name> <NAME>` | Renames the workspace. |
| `aetherctl move-to-workspace <id\|name>` | Moves the focused column to the workspace. |

The `workspace` of a window rule accepts an index or a name:

```toml
[window_rule]
app_id = org.example.Editor
title = *
width = 0.6
split = horizontal
workspace = code
```

## 3. Multi-Monitor Geometry

An output has its own position, resolution, refresh rate and scale. The configuration describes them:

```toml
[output]
name = left
x = 0
y = 0
width = 2560
height = 1440
refresh = 144000
scale = 1

[output]
name = right
x = 2560
y = 0
width = 1920
height = 1080
refresh = 60000
scale = 1
```

The headless mode accepts the same geometry on the command line:

```console
$ aether --headless --output 0,0,480,360 --output 480,0,480,360
```

Every output announces its own `wl_output` global with the geometry, the mode, the refresh, the scale and the name. The focus moves between outputs and a workspace or a column moves with it:

| Command | Effect |
|---|---|
| `aetherctl outputs` | The outputs: position, size, refresh, scale and the workspace that each one shows. |
| `aetherctl focus-output <id\|left\|right>` | Focuses an output, or the nearest one on the left or the right. |
| `aetherctl move-to-output <id\|left\|right>` | Moves the focused column to the workspace that the output shows, and the focus follows it. |
| `aetherctl move-to-workspace <id\|name>` | Moves the focused column to another workspace. |

The strip of every output is painted in the framebuffer: the windows of the workspace that an output shows sit at the position of that output plus the position of the pane, minus the camera of the workspace. A window on a workspace that is not shown on any output is not painted.

## 4. The Live Stream of the IPC

The request/response of the IPC is unchanged. A new command turns its socket into a stream of line-delimited JSON:

```console
$ aetherctl subscribe focus_changed workspace_changed layout_changed
{"ok":true,"result":{"subscribed":["focus_changed","workspace_changed","layout_changed"]}}
{"event":"focus_changed","output":0,"workspace":1,"column":0,"pane":0}
{"event":"workspace_changed","workspace":1,"count":2}
{"event":"layout_changed","workspace":1,"focus":0,"frame":418}
```

The topics are:

| Topic | Emitted when |
|---|---|
| `focus_changed` | The focused output, workspace, column or pane changes. |
| `workspace_changed` | The active workspace or the number of live workspaces changes. |
| `output_changed` | The active output or the number of outputs changes. |
| `window_opened` / `window_closed` | A client maps or unmaps a window. |
| `layout_changed` | The strip moved and the frame changed, at most a few times per second. |

Without a topic the subscription takes all of them. The stream never writes between the request and its answer: the answer is the first line, the events follow.

## 5. The Input Boundary and the Configuration

The native boundary opens the devices and the keymap. The domain never sees a device: it sees a keycode, a symbol, the modifiers and a pointer position, exactly like it sees a synthetic event.

```toml
[input]
rules = evdev
model = pc105
layout = us
variant = intl
options = compose:ralt
libinput = true
```

`libinput = true` (or `aether --libinput`) asks the boundary for the devices of the machine. Without it the keyboard map still exists and the synthetic input of the IPC and the window of the nested mode feed the same queue.

## 6. Verification

1. **Domain tests** — dynamic workspaces, movement of columns between workspaces and outputs, movement of a workspace to another output, the geometry of several outputs, the xkbcommon keymap and modifiers, the topics of the events, and a frame benchmark of four outputs and several workspaces under the `< 2 ms` budget.
2. **Headless end-to-end** — two virtual outputs with one client on each; the client receives `keymap`, `enter`, `modifiers`, `key` and the pointer events; a bound key is intercepted; a workspace and an output change in live; a column moves to the other output; `aetherctl subscribe` receives the events; the capture shows the pixels of each client at the computed screen coordinates.
3. **Nested with real devices** — `aether --nested --libinput` inside the Arch Linux guest. The keys of the virtual machine are injected by the hypervisor, read by libinput, translated by xkbcommon and delivered over `wl_keyboard`; a terminal (`foot`) and a client of the protocol receive them. Workspaces and outputs are operated in live.

The release of the milestone is a sealed and signed `0.4.0` package, verified inside the Arch Linux guest of the virtual machine with `sha256sum -c SHA256SUMS` and the headless and nested smoke tests.

## 7. The State Of The Road

| Area | State |
|---|---|
| `libinput` + xkbcommon, keymap `memfd` and modifier state | Implemented (private tree). |
| `wl_seat`, `wl_keyboard`, `wl_pointer` events to the focused client | Implemented (private tree). |
| Key-binding interception before the client | Implemented (private tree). |
| Dynamic workspaces, rename, cleanup and movement | Implemented (private tree). |
| Multi-output geometry, focus and movement | Implemented (private tree). |
| `aetherctl subscribe` event stream | Implemented (private tree). |
| Sealed `0.4.0` release and Arch Linux guest verification | Implemented (private tree). |
| Atomic modesetting and page-flip on bare metal | Milestone 4. |

The next milestone (**M4 — Bare-Metal Arch Linux DRM/KMS**) turns the compositor into the owner of `/dev/dri/card0`: atomic modesetting, VSync page-flip, `libseat` / `systemd-logind` session switching and the signed Arch Linux package.
