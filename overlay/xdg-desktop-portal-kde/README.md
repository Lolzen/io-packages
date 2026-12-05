# xdg-desktop-portal-kde-holo

Replaces Void's `xdg-desktop-portal-kde`.

| Patch | Source | Upstream |
|---|---|---|
| `screencast-1-steam-without-prompt.patch` | Valve's xdg-desktop-portal-kde 6.7.3-1.2 (SteamOS 3.9.3) and 6.8.2-1.1 (holo-main, unchanged), `0001-Skip-authentication-checks-for-Steam-in-the-screenca.patch` (Arjen Hiemstra, 2026-06-04); rebased onto 6.8.3, the added lines are Valve's | not upstream (Valve: "to be documented") |
| `screencast-2-steam-by-caller.patch` | Io | Io only (needed without systemd) |

Why:
- Steam asks the screen cast portal for the screen when it starts in the
  desktop (persist mode 2, with its restore token). Without saved restore
  data Plasma shows its *Share screen with* dialog; Valve's patch shares all
  screens with Steam without asking, as on SteamOS.
- Valve's patch matches the app id `steam`, which xdg-desktop-portal takes
  from the caller's systemd user unit (`app-steam@….service` on SteamOS).
  Void builds xdg-desktop-portal without systemd, so on Io every host
  application has an empty app id (captured 2026-10-29: Steam's
  `CreateSession`, `SelectSources` and `Start` all reached the backend with
  `""`). The second patch recognises Steam by the caller instead: the
  request handle carries the sender's unique bus name, the session bus
  gives its process, and its executable must be Steam's client
  (`steamrt64/steam`, or `ubuntu12_32/steam` of the 32-bit client). Only
  for an empty app id; a real app id still decides as in Valve's patch.

Trust: as with Valve's check, a program that names itself like Steam's
client gets the screen without a prompt; on SteamOS a program started under
a systemd unit named for Steam does. Host programs are not sandboxed either
way.

Steam's saved choice wins: with valid restore data (a choice made in the
dialog earlier, with *Allow restoring*) the portal restores that choice and
the patches do not apply.

Both apply to 6.8.3 in this order after Void's
`0001-Revert-Add-a-test-for-the-settingsportal.patch` (autotests only),
without fuzz (checked 2026-11-24; 6.8.4 unchanged, 2026-12-05). 6.8.3 rewrote `Start()` (the dialog and
the stream start became futures), so Valve's block now sits before
`message.setDelayedReply(true)`, right after the restore data is read, as
in 6.7/6.8.2; Io's function and the changed condition are unchanged.

Valve's 6.8.2-1.2 (holo-main, 2026-12-02) adds
`0002-globalshortcuts-Allow-modifier-only-shortcuts.patch` (David Redondo,
a modifier key alone can be entered as a global shortcut, as in System
Settings). It is on KDE's Plasma 6.8 branch after 6.8.4 and comes with
Void's 6.8.5 (tarballs 2027-01-05); not taken (Georg, 2026-12-05).

Way back: when Valve's patch is upstream, the first goes; the second stays
as long as xdg-desktop-portal gives host applications no id without
systemd, unless Steam registers its id with the portal's host registry.
