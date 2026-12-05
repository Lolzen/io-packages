# kwin-holo

Replaces Void's `kwin` and `kwin-devel`.

| Patch | Source | Upstream |
|---|---|---|
| `inputmethod-skip-fake-input-events.patch` | Valve's kwin 6.8.2-1.5 (jupiter-main, 2026-12-04), `0006-inputmethod-Skip-input-events-from-fake-input.patch` (David Edmundson); one hunk's context rebased onto 6.8.3, the added lines are Valve's | not upstream ("currently deck specific") |
| `keymap-1-xwayland-keymap-actions.patch` | same, `0001-Fix-xwayland-keymap-changes.patch` (David Edmundson) | master `4e025bd0c4` (Plasma 6.9), not on the 6.8 branch |
| `keymap-2-reset-custom-symbol-keymap-lazily.patch` | same, `0002-Reset-custom-symbol-keymap-more-lazily.patch` (David Redondo); one hunk in `src/input.cpp` moved by 6 lines | master `fa84ee1bd6` (Plasma 6.9), not on the 6.8 branch |
| `load-current-brightness-from-device.patch` | same, `0002-Load-current-brightness-from-device.patch`; line numbers rebased onto 6.8.4 | not upstream (KDE bug 508163) |

Why:
- Fake input: Steam's on-screen keyboard commits whole keysyms through
  libei. While another input method that grabs the keyboard is active in
  kwin (`plasma-keyboard`), they were passed to it and lost. Input from
  libei now goes straight to the client; a physical keyboard still goes
  through the input method. kwin 6.8.3 has an environment variable for the
  same purpose (`KWIN_DEVICE_SKIPS_INPUT_METHOD`, a list of device names);
  Valve keeps its patch, so does Io.
- Keymaps for Xwayland (keymap-1, keymap-2): kwin hands X11 clients a
  temporary keymap for a symbol that is not on the current layout (what
  Steam's keyboard sends for, say, `€`). With libxkbcommon 1.12 and later
  (Void has 1.13) that keymap lacked an `actions` line and Xwayland
  silently ignored the whole keymap (keymap-1, generated as gamescope does
  it). kwin also reset the keymap right after the key event, and an X11
  client that fetched the keymap late got the old one again (keymap-2: the
  reset waits for the next key event).
- Brightness: when kwin picks up the backlight, it takes the device's
  current brightness instead of the value it saved, so the desktop keeps
  the brightness set in game mode. Io did this without a kwin build
  (`io-plasma` writes the value into kwin's output configuration before kwin
  starts); with this patch that step can go.

In kwin 6.8.4 and dropped from the overlay: Valve's 0009 (input backends
started after the input redirection exists, `a96ceac`) and 0010 (only
"device added" events from libinput during start-up, `9f86763`), Io's
input-1 and input-2 on 6.8.3. In 6.8.3 already: libei 1.6 keysym and text
events, no modes below 480p, the three suspend patches of MR 10127, Valve's
0007/0008.

All four apply to 6.8.4 after Void's `cross.patch`, in the order holo.sh
applies them, without fuzz or offsets (checked 2026-12-05). Not compiled
here (kwin needs Qt 6.11 and KDE Frameworks this container does not have);
Valve builds the same four on 6.8.2.

Way back: keymap-1 and keymap-2 go with Plasma 6.9 (February 2027). The
fake input and brightness patches stay until they are upstream or Valve
drops them.
