# Milestone 10 — Live Usability Audit (1.0.2)

Aether 1.0.2 is the result of a full live audit of the daily-driver
surface: ten scenarios were run against the **installed package** on a
real Arch guest, with real keyboard and mouse injection, real captures
of the frame, and the real `stderr` of every process of the session.

The audit found and fixed **thirty defects** that a person meets
in an ordinary session. None of them is a crash of the core: they are
the small wrongnesses that make a compositor feel broken — a cursor
that covers a quarter of the screen, a screenshot that shows a
different frame than the display, a terminal that types in upper case,
a workspace that loses its windows, a lock that a second client can
dismiss.

The second round of the audit, run against the installed package of
the first one, added seven more: the window of X11 that never
arrives, the keys of the launcher that reach the bar instead, the
clients of the clipboard that die with the message of a null listener,
and the identifiers of the clipboard that the library of the client
refuses.

## 1. Defects Found And Fixed

| ID | Symptom | Root cause | Fix | Regression test |
|---|---|---|---|---|
| AUD-01 | The mouse cursor is drawn as a white arrow that covers a quarter of the screen (a giant white band across the display) | The cursor quad was drawn with the *fullscreen* program, whose `u_size` is the size of the screen; the vertex shader mapped the 12×16 texture across the whole quad, so the arrow was stretched over every pixel of the display | A dedicated cursor program with its own 12×16 texture and its own uniform of the screen size; the cursor is now a small arrow at the pointer | the regression test of the cursor geometry |
| AUD-02 | The screenshot (`grim`, `wl-screenshot`) shows a different frame than the display: the desktop is missing, the terminal is black | The GPU readback overwrote the CPU framebuffer of the compositor, destroying the scene it had just uploaded | The GPU keeps a capture buffer of its own; the readback copies into it and never touches the frame of the compositor | the regression test of the capture path |
| AUD-03 | The client of the frame is dropped after a few dozen frames: `failed to read events from the Wayland socket: Broken pipe` | The table of the buffers of the client held every buffer the client ever created; a terminal that recycles the buffers of its pool filled the table after 32 frames and the compositor disconnected it | The buffer that a surface leaves behind is released and reclaimed when the surface takes the next one; the table never grows with the frames | `test_the_table_of_the_buffers_is_reclaimed` |
| AUD-04 | The window of a terminal turns black when the client recycles its buffer | The buffer was removed from the table while a surface still showed it, so the pixels of the window were gone | A buffer that a surface still shows keeps its pixels; it leaves the table when the surface takes another one | `test_the_buffer_of_a_surface_keeps_its_pixels` |
| AUD-05 | Everything the user types comes out in upper case (`ECHO` instead of `echo`), and the shortcuts of the compositor do not answer | The compositor sent its **internal** modifier bits in the `wl_keyboard.modifiers` event, but the protocol carries the **XKB** mask: the control of the compositor is the bit two and the protocol reserves the bit two for the lock, so the client read every control as *Caps Lock* | The event carries the masks of XKB of the key, taken at the moment of the key; the client reads the control in the bit of the control and the super in the bit of the mod4 | `test_the_modifiers_travel_in_the_mask_of_xkb` |
| AUD-06 | A burst of keys loses the events: the keys of a burst arrive late or not at all | The queue of the input held 64 events and the compositor only drained it once per frame | The queue holds 1024 events and the compositor drains it on every turn of the loop | the regression test of the size of the queue |
| AUD-07 | The keys that the compositor consumes leave the modifiers stuck in the client | The compositor sent the state of the seat instead of the state of the event; during a burst the state of the seat is already the state of the last key | The modifiers travel with the event and not with the state of the seat | `test_the_modifiers_travel_in_the_mask_of_xkb` |
| AUD-08 | The four base workspaces of the configuration lose their windows when a client leaves | The cleanup of an empty workspace removed the workspaces of the configuration as well | The configuration declares how many workspaces are the base of the session; the cleanup never takes them away | `test_the_base_workspaces_survive_the_cleanup` |
| AUD-09 | The focus stays in the workspace that a column left | The move of a column to another workspace moved the window but not the focus | The focus follows the column that moves | `test_the_focus_follows_the_column_that_moves` |
| AUD-10 | The view stays panned to the column that a closed window leaves behind | The camera was not recomputed when a window closed | The camera follows the focus when a window closes | `test_the_camera_follows_the_focus_when_a_window_closes` |
| AUD-11 | `Super+F` does nothing on a column that is not split | The toggle of the full width only answered on a split column | The toggle works on any column and restores the previous width | `test_the_full_width_works_on_a_plain_column` |
| AUD-12 | `Super+-` and `Super+=` resize the wrong side of the window | The directions of the resize were exchanged | The resize out grows the window and the resize in shrinks it | `test_the_resize_grows_the_column` |
| AUD-13 | The interactive resize acts on the first pane of a column instead of the focused one | The interactive resize did not read the focused pane | The resize acts on the pane that has the focus | `test_the_resize_grows_the_focused_pane` |
| AUD-14 | The tables of the clipboard grow until the compositor drops the client | The tables of the sources, the devices and the offers of a client were never reclaimed | The tables are reclaimed when the client releases them | `test_the_tables_of_the_clipboard_are_reclaimed` |
| AUD-15 | A source of the clipboard loses its mime types | The types of a source were not stored with the source | Every source keeps its own types | `test_every_source_keeps_its_mime_types` |
| AUD-16 | The close of a window of X11 closes the wrong window, or none | The bridge of the X server identified the windows by their title | The bridge identifies every window by its identifier, and the close request reaches the window that asked for it | `test_the_title_of_a_window_of_x11_is_bound_to_its_id` |
| AUD-17 | The session unlocks itself when the lock client goes away | The session dropped the lock when its client left | The session keeps the lock until a lock client unlocks it | the end-to-end tests of the session lock |
| AUD-18 | The shortcuts of the compositor answer while the session is locked | The keybindings of the compositor ran in the locked session | The locked session answers the lock client only | the end-to-end tests of the session lock |
| AUD-19 | The lock client ignores the shift of the keyboard | The lock client did not read the mask of the modifiers | The lock client reads the modifiers of the event | the end-to-end tests of the session lock |
| AUD-20 | `aetherctl lock` fails with a wrong socket | The client of the IPC looked for the socket in the wrong place | The client reads the socket of the runtime | the end-to-end tests of the session lock |
| AUD-21 | The pages of the cheatsheet can run past the last page and the text is cut | The page counter did not stop at the last page and the row of the footer was painted outside the card | The page is clamped and the footer stays inside the card | the end-to-end tests of the bar |
| AUD-22 | The launcher does not open the program of a desktop entry, and a failure is silent | The parser of the desktop entries did not read the command, and the error of a failed program was dropped | The parser reads the command and the launcher shows the error | the end-to-end tests of the bar |
| AUD-23 | The calendar loses the day that the mouse points at, and the clock of the bar does not restore the focus | The click of the calendar did not mark the day, and the focus of the seat did not return to the window | The calendar marks the day and the focus returns | the end-to-end tests of the bar |
| AUD-24 | A client of X11 never appears in the strip: the window stays unmapped and the strip shows nothing | The bridge of the X server drained the queue of the library one event per wakeup of the socket; the map request and the creation of the window stayed in the queue and never reached the bridge | The bridge drains the queue whole on every turn | The scenario 9 of the audit (the client of X11 opens) |
| AUD-25 | The window of the X server is never redirected, so the rootless mode of Xwayland refuses to build the surface of the client | The bridge redirected the subwindows of the root once, when the session started; the windows that arrive later were not redirected, and Xwayland only builds a surface for a redirected window | The bridge repeats the redirect when a window arrives | The scenario 9 of the audit (the client of X11 opens) |
| AUD-26 | The window of X11 has no title and cannot be closed: `Super+C` closes nothing | The compositor took the identifier of the X11 window from the wrong argument of `get_xwayland_surface` (the new object of the surface) and ignored the serial that names the window | The compositor binds the serial of the surface and reads the window of the X server from the bridge of the helper | `test_the_serial_binds_the_window_of_x11_to_its_surface` |
| AUD-27 | The keys of the launcher never reach it: the bar receives them and the launcher stays open | The layer surface was resolved by its number alone, and the number of a surface is private to its client: the bar and the launcher show a surface with the same number | The owner of the keyboard and of the pointer is the client, never the number | `test_the_layer_surface_belongs_to_its_client` |
| AUD-28 | Every client of the clipboard dies with `listener function for opcode 5 of wl_keyboard is NULL` | The compositor sent the event of the repeat rate to every client; the event arrived with the version four of the keyboard and many clients do not carry the listener of it | The keyboard of the client carries the keymap and nothing else | `test_the_keyboard_carries_no_repeat_event` |
| AUD-29 | The clipboard of the session dies with `not a valid new object id` | The identifier of an offer of the clipboard was taken from the count of the offers, and the count is reused when an offer leaves: the compositor sent the same identifier twice | The identifiers that the compositor creates for a client live in the space of the server and follow each other | `test_the_offer_of_the_clipboard_carries_the_id_of_the_server` |
| AUD-30 | The state of the calendar of the bar is not observable outside of the session | The bar wrote its state only when the variable of the bridge was set in its environment | The bar writes the state of the calendar in the runtime of the user by default | The scenario 7 of the audit (the calendar opens and closes) |

## 2. The Ten Scenarios Of The Audit

| # | Scenario | What it proves |
|---|---|---|
| 1 | Clean session start | The bar arrives alone with five workspaces, the telemetry, the clock and the `?`; the session reports the GLES2 renderer with the blur active |
| 2 | Keyboard stress in a terminal | 131 real keys (60 `Enter`, real commands, `Backspace`, `Tab`, `Shift`, upper case, digits and symbols) leave the same terminal alive, write `/tmp/qa.txt` with exactly `QA_OK_123`, and the `stderr` of the client holds no protocol error |
| 3 | Five workspaces, by keyboard and by mouse | The five workspaces of the configuration are alive from the first second, the dots of the bar follow the reality, and the keyboard moves the strip |
| 4 | Strip, focus, split, resize and close | Three terminals, the focus, the split, the resize and the close settle without a crash and without a `defunct` process |
| 5 | Launcher | `Super+R` opens the launcher, the program starts, `Esc` cancels, and the terminal of the user is never killed |
| 6 | Cheatsheet | The `?` of the bar and `Super+/` open the card, `PgDn`/`PgUp` paginate it, `Esc` closes it and the focus returns to the terminal |
| 7 | Calendar | The click on the clock opens the calendar, the arrows move the month, `Esc` closes it and the focus returns |
| 8 | Lock screen | The lock is opaque over the whole screen, the unlock restores every client and the keyboard answers again |
| 9 | X11 and the clipboard | A client of X11 opens as a column of the strip, the title of the window is the title of the X server, `Super+C` reaches it as `WM_DELETE_WINDOW`, no column stays behind, and the clipboard of the session travels with its real text between two clients |
| 10 | Visual inspection | Every capture of the session is inspected for the padding, the margins, the rounded corners, the clipping of the blur, the contrast of the cursor and the alignment of the bar |

## 3. Verification

| Check | Result |
|---|---|
| Suite | 20 test files, 0 failed; the frame budget of the core stays under 2 ms |
| Package | `makepkg -Cf`, `pacman -U` and the installed hashes identical to the release `SHA256SUMS` |
| Session | `aether-session` and `aether-bar` are alive; zero `defunct` processes; zero scratch files in `/tmp` |
| GPU | `renderer:"gles2"`, `blur_active:true` on the Arch guest |
| Scenarios | The ten scenarios of the audit run green on the installed package |

## 4. State Of The Road

| Area | State |
|---|---|
| The ten live scenarios and the capture of the frame | Implemented (private tree). |
| The mask of the modifiers of the protocol | Implemented (private tree). |
| The reclamation of the tables of the client | Implemented (private tree). |
| The cursor, the capture and the readback of the GPU | Implemented (private tree). |
| The 1.0.2 package and its sealed tarball | Implemented (private tree). |
