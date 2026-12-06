# Milestone 9 — Hyprland-Familiar Keybinds & Interactive Help Cheatsheet

Aether 1.0.1 completes the daily-driver keyboard surface. The defaults
follow the familiar Hyprland conventions, every binding remains a normal
`[keybind]` entry, and the bar opens a live cheatsheet that is generated
from the compositor's current binding table.

## 1. Default Keyboard Map

| Keys | Category | Action |
|---|---|---|
| `Super+Return`, `Super+Q` | Apps & Session | Launch the terminal (`foot` by default, overridable with an `exec` binding) |
| `Super+C` | Apps & Session | Close the focused window (`xdg_toplevel.close`) |
| `Super+R`, `Super+D` | Apps & Session | Launch `aether-launcher` |
| `Super+Alt+L` | Apps & Session | Launch `aether-lock` |
| `Super+M` | Apps & Session | Leave the session cleanly |
| `Super+Shift+R` | Apps & Session | Reload the configuration |
| `Super+/`, `Super+F1` | Help | Toggle the interactive cheatsheet |
| `Super+H/J/K/L`, `Super+Left/Down/Up/Right` | Focus & Move | Move focus |
| `Super+Shift+H/J/K/L`, `Super+Shift+Left/Down/Up/Right` | Focus & Move | Move the focused column/pane |
| `Super+V`, `Super+S` | Split & Resize | Split vertically / horizontally |
| `Super+F` | Split & Resize | Toggle full width and the previous width |
| `Super+-`, `Super+=` | Split & Resize | Resize interactively |
| `Super+Alt+1…4` | Split & Resize | Width presets (third, half, two thirds, full) |
| `Super+1…9` | Workspaces | Switch to workspace N |
| `Super+Shift+1…9` | Workspaces | Move the focused column to workspace N |

The defaults are collision-free: each `(modifiers, key)` pair appears
once. A single `[keybind]` section replaces the default table, so every
entry is fully user-owned; `aetherctl reload` applies it live.

The action engine now has native `exec`, `close`, `exit` and `help`
actions. `aetherctl close`, `aetherctl exit` and `aetherctl help` expose
the same operations over the IPC. `exec` spawns the configured program
inside the session environment; `close` sends the shell close event;
`help` toggles the visible cheatsheet state.

## 2. Live Cheatsheet

The cheatsheet is a third `zwlr_layer_shell_v1` surface owned by
`aether-bar`, centered in the `overlay` layer and keyboard-exclusive
while it is visible. It is opened by:

1. the `?` button in the top bar (`[bar] show_help = true` by default);
2. `Super+/` or `Super+F1`;
3. `aetherctl help`.

The button uses the same layer pointer routing as the workspace dots.
The card is painted with the dark palette, the `#7aa2f7` accent, rounded
corners, bitmap type and the GPU blur path. It is closed by `Esc`, the
same `?` button, `Super+/`, or `aetherctl help close`.

The contents are never hardcoded. Every time it opens, and while it is
open, the bar reads `aetherctl keybinds` and groups the result into
`Apps & Session`, `Focus & Move`, `Split & Resize`, `Workspaces` and
`Help`. A configuration override followed by `reload` is therefore
visible without restarting the bar. The card paginates nine rows at a
time; `PgUp`/`PgDn` move between pages.

## 3. Verification

| Check | Result |
|---|---|
| Suite | 19 test files, 0 failed; frame-budget assertions under 2 ms |
| Default bindings | Collision-free test; `Super+Return`, `Super+C`, `Super+/`, `Super+F1`, arrows, workspaces and presets checked |
| Close | `aetherctl close` sends the shell close event and the probe exit removes its column |
| Help input | Bar `?` click opens; `Esc` closes; `Super+/` reopens |
| Dynamic table | The cheatsheet is built from `aetherctl keybinds`; the override test replaces the table and the bar rereads it |
| Bar button | `?` visible in the top bar with the accent palette |
| Package | `makepkg -Cf`, `pacman -U`, `sha256sum -c SHA256SUMS` and installed hashes (1.0.1) |
| GPU | `renderer:"gles2"`, `blur_active:true` on `aether-arch` virgl |

| Frame | Path |
|---|---|
| The 1.0 desktop with the `?` button, workspace indicators, telemetry and a real terminal | `assets/screenshots/desktop-1.0.png` |
| The live cheatsheet in the centered overlay above the terminal | `assets/screenshots/keybind-help-overlay.png` |

## 4. Live Usability Hotfix (1.0.1)

The first live session with 1.0.0 exposed four daily-driver defects. The
1.0.1 package fixes them without changing the public protocol:

| Area | Fix |
|---|---|
| Keyboard | `wl_keyboard.key` now carries the pure evdev code that `libinput` reports (`KEY_A = 30`, `KEY_ENTER = 28`). The extra `- 8` was removed; the client adds the eight of `xkbcommon` itself. The `[input] layout` key still wins, and `XKB_DEFAULT_LAYOUT` supplies the layout when the configuration does not set one. |
| Session bar | `aether-session` starts `aether-bar` automatically once both the Wayland display and the IPC socket are live, and supervises it as a child. `--no-bar` and `AETHER_NO_BAR=1` keep the slot free for a replacement such as `waybar`. Stale runtime sockets are removed before the new compositor binds. |
| Pointer | A crisp white arrow with the dark `#101018` border is painted into the CPU framebuffer and again after the GLES2 windows, so it is visible on the DRM scanout, the shm path and above DMA-BUF clients. Both relative and absolute `libinput` motion repaint it live. |
| Children | The compositor reaps finished children at the loop boundary, and frame callbacks, pools, buffers and `wl_callback` objects leave the client tables when they end. Closing a terminal leaves no `defunct` process behind. |

### Live verification on the Arch guest

| Check | Result |
|---|---|
| Suite | 19 test files, 0 failed; frame-budget assertions under 2 ms |
| Key wire unit test | `wl_keyboard.key` sends `KEY_A = 30` and `KEY_ENTER = 28` with no offset |
| Bar | `aether-session` alone brings up the bar with five workspaces, CPU/MEM/NET widgets, clock and `?` |
| Real keyboard | `Super+Return` opens `foot`; injected keys write `/tmp/keycheck.txt` with exactly `AETHER_KEY_OK` |
| Help | `Super+/` opens the overlay and `Esc` closes it (`help status` 1 then 0) |
| Pointer | The arrow is visible in `grim` captures at the live pointer position and moves with relative and absolute events |
| Children | `Super+C` closes `foot`; zero `defunct` processes remain |
| Package | `makepkg -Cf`, `pacman -U` and installed hashes identical to the release `SHA256SUMS` |

## 5. State Of The Road

| Area | State |
|---|---|
| Hyprland-familiar defaults and collision-free table | Implemented (private tree). |
| `exec`, `close`, `exit` and `help` actions plus IPC | Implemented (private tree). |
| `aetherctl close` / `aetherctl help` | Implemented (private tree). |
| X11 `WM_DELETE_WINDOW` close bridge through the XWM | Implemented (private tree). |
| Bar `?` button and overlay cheatsheet | Implemented (private tree). |
| Dynamic `aetherctl keybinds` table and pagination | Implemented (private tree). |
| Live GPU verification and 1.0.1 package | Implemented (private tree). |
| Scrollable help wheel and custom cheatsheet grouping | Later milestones. |
