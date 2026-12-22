# Io overlay: Void packages with Io's patches

Some Void packages need a patch that Void does not carry, mostly one of
Valve's from SteamOS. Io builds such a package as a package of its own,
`<name>-holo`, that replaces Void's `<name>`:

- the name cannot collide with Void's, so the repository order does not
  matter (xbps takes a package from the first repository that has it, and
  Void's repositories come before Io's);
- a Void update of `<name>` never replaces the patched package on the Deck;
- the `-holo` suffix shows at a glance which packages are Io's stand-ins.
  (Packages named `holo-*`, such as `holo-sudo`, are Valve's own packages
  with Valve's names; they are not overlays.)

## How it works

An overlay is a directory `overlay/<name>/`, named after the Void package:

| File | Content |
|---|---|
| `overlay.conf` | `base_version`: the Void version the patches are made for. `io_revision`: 1..99, raised whenever the patches change |
| `patches/*.patch` | applied after Void's own patches (as `zz-io-*.patch`) |
| `template.append` | optional: lines added at the end of the generated template, for build settings (`CFLAGS`, ...) |
| `INSTALL` | optional: an xbps INSTALL script for the generated package (Void's package must not have one) |
| `overlay.conf`: `lib32=yes` | optional: the overlay is built for i686 as well, and its `-32bit` packages replace Void's (see below) |
| `README.md` | what each patch does, where it comes from, upstream state, way back |

`overlay/holo.sh gen <name>` copies Void's `srcpkgs/<name>` in
void-packages to `srcpkgs/<name>-holo`, adds the patches and rewrites the
template: `pkgname` and every subpackage get the `-holo` suffix; each one
`replaces` the Void package it stands for and `provides` it, at the
overlay's own revision. The revision is Void's revision × 100 +
`io_revision` (Void's `0.8.4_1` + `io_revision=1` gives `0.8.4_101`), so a
rebuild in Void and a change of Io's patches both give a newer package.
Nothing generated is committed: the template always follows Void's current
one.

`build.sh` does this by itself:

```
./build.sh -p MangoHud-holo      generate from Void's MangoHud, build, publish
./build.sh -p --overlays         every overlay whose current build is missing
overlay/holo.sh check            status of all overlays, changes nothing
```

`build.sh` pulls void-packages first, then for each overlay:

1. Void's version equals `base_version` → generate, build, publish.
2. Void only bumped the revision → same, with the new revision.
3. Void's version differs from `base_version` → **not built**, the run ends
   with exit status 2 ("REVIEW"). Check the patches against Void's new
   version (still needed? still apply?), then set `base_version` to it, or
   remove the overlay (see "Way back").

`publish.sh` publishes the overlay packages with Io's own; their names come
from `holo.sh names`.

Io's own templates (`io-desktop`, `holo-networkmanager-config`, ...) depend on
the `-holo` names, not on Void's: a dependency on the Void name is met by
the `provides` on an installed system, but when an image is built from
scratch xbps could pick Void's package for it, next to the stand-in.

The same holds between overlays: holo.sh gives a dependency on a package
of another overlay its `-holo` name (NetworkManager-holo depends on
`wpa_supplicant-holo`, not on Void's `wpa_supplicant`). With the Void name
an update replaced wpa_supplicant-holo with Void's wpa_supplicant on the
Deck (2026-10-21), and io-desktop's dependency was left unmet.

By default only x86_64 is built: Void's `-32bit` package of an overlaid
package stays Void's (its dependency on the 64-bit package is met by the
`provides`). With `lib32=yes` in `overlay.conf` (mesa), build.sh
builds the overlay for i686 too; xbps-src turns that build into
`<sub>-holo-32bit` packages for the multilib repository, with `replaces`
and `provides` of Void's `<sub>-32bit`, and publish.sh publishes them with
the 64-bit ones. Io's templates then depend on the `-holo-32bit` names.
xbps-src itself drops the `provides` of `-32bit` packages (it reads them
from a state file no hook writes), so holo.sh adds a `post_install` step
that writes that file in the i686 build; without it Void's `-32bit`
packages that depend on, say, `libgbm-32bit` would be left broken.

After a Void update, run `./build.sh -p --overlays` before updating the
Deck: between a Void revision bump and Io's rebuild, Void's `-32bit`
package can ask for a newer revision than the overlay provides.

## Way back

When Void's package contains the fix (or the patch is dropped), remove the
overlay and switch the dependency in `io-desktop` back to Void's name.
On the Deck, Void's package does not replace `<name>-holo` by itself: an
Io package (for instance `io-base`) gets `replaces="<name>-holo>=0"` for
one release, so the update removes the overlay package and installs Void's.

## Overlays

| Overlay | Replaces | Void base | Patches | Upstream | Since |
|---|---|---|---|---|---|
| [MangoHud](MangoHud/README.md) | MangoHud, MangoHud-mangoapp | 0.8.4 | mangoapp renders once per game frame (`2c1dc52`) | master, not in 0.8.4 | 2026-10-05 |
| [NetworkManager](NetworkManager/README.md) | NetworkManager, libnm, NetworkManager-devel | 1.58.1 | Wi-Fi: after resume scan only the last-associated frequency (all channels at once when the access point is not there); an IPv4 address keeps being defended after DHCP (no false conflict from the device's own interfaces) | MR 2514 open; the ARP fix on main (MR 2586) | 2026-10-05 |
| [bluez](bluez/README.md) | bluez, libbluetooth and subpackages | 5.88 | LE resolving list fix (Steam Controller suspend); Switch Pro Controller not forced active | not merged / not sent | 2026-10-05 |
| [iwd](iwd/README.md) | iwd | 3.12 | 3 station fixes (BSS cache, pending BSS, stale scans) | not in iwd | 2026-10-11 |
| [kwin](kwin/README.md) | kwin, kwin-devel | 6.8.4 | brightness from the device; Steam keyboard input from libei past a grabbing input method; Xwayland keymaps for symbols off the layout (libxkbcommon 1.12+, late keymap reset) | brightness, fake input: not upstream; keymaps: kwin master (6.9) | 2026-10-11 |
| [wpa_supplicant](wpa_supplicant/README.md) | wpa_supplicant | 2.12.2 | SAE wrong-password detection; 2 rescan fixes (6 GHz); WNM, MBO and other options from Valve's configuration | not in hostap | 2026-10-11 |
| [xorg-server-xwayland](xorg-server-xwayland/README.md) | xorg-server-xwayland | 24.1.15 | libei: text as keysyms (Steam keyboard in the desktop, with kwin-holo); Valve's two seamless-start reverts left out (black flash on Io) | not in 24.1.15 | 2026-10-11 |
| [python3-hid](python3-hid/README.md) | python3-hid | 1.0.4 | pyhidapi 1.0.6 (`BusType`, `bus_type`), as Valve's controller updater needs | released in 1.0.6 | 2026-10-12 |
| [elogind](elogind/README.md) | elogind, libelogind, elogind-devel | 252.39 | runit service sets `SYSTEMD_BYPASS_HIBERNATION_MEMORY_CHECK=1`, as Valve's logind drop-in (hibernation); no segfault of `e-poweroff`/`e-reboot` (#341) | the variable: Valve's configuration; the fix: elogind main `e7c9887d`, not in 252 | 2026-10-26 |
| [mesa](mesa/README.md) | mesa and all subpackages, and their -32bit packages | 26.2.8 | OpenGL frame limiter; explicit sync for VM operations (Forza); pageable device-local memory; no global BO list for gamescope (stutter) | Valve only | 2026-10-17 |
| [xdg-desktop-portal-kde](xdg-desktop-portal-kde/README.md) | xdg-desktop-portal-kde | 6.8.4 | Steam may share the screen without Plasma's prompt (Valve's patch), recognised by its process without systemd | Valve only; the recognition Io only | 2026-10-29 |
| [plymouth](plymouth/README.md) | plymouth, plymouth-devel, plymouth-data | 22.02.122 | Splash kept on screen when plymouth quits; HDR/content type for TVs; Valve's script and scraping extensions | Valve only | 2026-12-22 |
| [plasma-workspace](plasma-workspace/README.md) | plasma-workspace, kworkspace, plasma-workspace-x11, plasma-workspace-devel | 6.8.4 | Qt Virtual Keyboard components for the lock screen | Valve only | 2026-11-24 |
| [plasma-desktop](plasma-desktop/README.md) | plasma-desktop | 6.8.4 | lock screen shows its own on-screen keyboard again (revert) | Valve only | 2026-11-24 |
| [wireplumber](wireplumber/README.md) | wireplumber, wireplumber-devel, wireplumber-elogind | 0.5.19 | Steam's mono audio switch no longer drops playing streams (MR 942, 943) | master, not in 0.5.19 | 2026-11-27 |
| [orca](orca/README.md) | orca | 48.6 | SIGUSR1 reloads settings, SIGUSR2 stops speaking (SteamOS Manager sends them); language switching | Valve only | 2026-10-29 |

## Hand-written stand-ins

Packages that replace a Void package but are not built from Void's
template (other source, other version), in `srcpkgs/`:

| Package | Replaces | Why |
|---|---|---|
| `ibus-anthy-holo` | ibus-anthy (Void 1.5.16) | Valve's fork of 1.5.14 (bjj/ibus-anthy `0962741`) with the settings Steam's keyboard writes; Valve's commits do not apply to 1.5.16. Was `ibus-anthy-jupiter` |
| `steam-jupiter` | steam | Valve's Steam package for the Deck, Valve's name |

## Candidates for review

Valve patches that were set aside because each would have cost a fork of
a Void package (evaluation of 2026-10-04,
`claude/reports/eval-patched-arch.md` in the project) are all overlays now;
the last, mesa, since 2026-10-17.

Not candidates (upstream already, Steam Machine/OLED only, or systemd
only): see the evaluation report.
