# Packages

All packages live in [io-packages/srcpkgs](https://github.com/Lolzen/io-packages/tree/main/srcpkgs)
and are published to the [io-repo](https://github.com/Lolzen/io-repo/releases/tag/current)
release. `io-desktop` pulls in everything; the image build installs nothing
else. Differences to Valve's originals are listed in [Deviations](Deviations).

## Io's own

| Package | Contents |
|---|---|
| `io-desktop` | Metapackage: the whole system. It stands in for Void's `base-system`, which would pull in Void's own kernel next to Io's (`linux-neptune`; Void's kernel does not boot the Deck), and lists base-system's other packages itself. Plus Steam, gamescope, PipeWire with `wireplumber-elogind` (`wireplumber-holo`, see Deviations), KDE Plasma with `plasma-keyboard`, vim and nano, `wireless-regdb`, `gstreamer1-pipewire`, IBus with the engines for Steam's keyboard and the Noto CJK fonts, and all packages below, including the overlay packages in place of Void's |
| `io-base` | Repository configuration (and keeping elogind's D-Bus activation file out on updates), elogind drop-in (the power key is left to `steamos-powerbuttond`), dracut configuration (SD card modules and amdgpu, Plymouth), ALSA routed through PipeWire, `timedatectl` replacement, `/usr/share/i18n/SUPPORTED`, shutdown hook closing SSH sessions, SteamOS's Bluetooth settings (`/usr/share/io/bluetooth/main.conf`, read by `bluetoothd`), GRUB without its menu and SteamOS's `amdgpu.dcdebugmask` (`/etc/default/grub`, set by `INSTALL`), `io-bootnext` (*Restart* starts Io again, see [Architecture](Architecture)), a kernel hook that removes old kernels after a kernel install (`vkpurge`, see [Kernel](Kernel)), NetworkManager's connectivity check (GNOME's endpoint) |
| `io-changelog` | SteamOS patch-notes replacement, enabled by default in images and on first install; remove `/var/service/io-changelog` to opt out. While running it disables Io's CEF LAN port forward; it consumes the package summary produced by `io-atomupd`'s `io-update` and Io's notes in `/usr/share/io/changelog/steam.json` (headline, notes, and the `date` that places them before later Steam client updates) |
| `io-session` | Login and sessions: SDDM service `io-sddm` and its settings, session files, `io-start`, `io-gamemode`, `io-plasma`, `steamos-session-select`, memlock limit, session logs (`io-devmode`), `io-grow-storage` and its desktop entry, capability core service (gamescope, kwin), `KillUserProcesses` for elogind. Game mode as Valve's session: Valve's `steam-launcher` and short-session tracker, the low-disk check before start, the HDMI-CEC daemons, Steam's notification daemon, `ibus-daemon` for Steam's keyboard, `drm_janitor` when gamescope exits, the OLED's mura correction and filter chain, the Steam Machine's audio profile. `io-manager-session`: what Valve's user units do for SteamOS Manager at session start. SDDM's `holo.conf`, Valve's `holo-session-select` (`steamos-session-select`). `STEAM_USE_WPASUPPLICANT=1` in both sessions |
| `io-atomupd` | System updates with xbps behind Steam's interfaces: `com.steampowered.Atomupd1` (runit service `io-atomupd`), `/usr/bin/steamos-update`, `/usr/libexec/io/io-update` |
| `io-factory-reset` | Io's factory reset: user data erased at the next start (core service), OS repaired in place with xbps; `steamos-reset-tool` (and `holo-reset-tool`) for Steam's factory reset, also behind `FactoryReset1` and `steamos-factory-reset-config`, and from a terminal |
| `io-branding` | Logo, Plymouth boot splash theme (the still logo at boot; during firmware updates the animated *Io Torus* with title and progress, sprites drawn at build time by `build_assets.py`), the picture for Steam's update screen, fastfetch configuration |
| `io-release` | `os-release` and `lsb_release`, which Steam shows under Settings → System; kept in place after `base-files` updates |

## Ported from Valve

| Package | Upstream | Contents |
|---|---|---|
| `steamos-manager` | `steamos-manager` (Valve's main of 2026-12-23, after 26.4.1, from a GitHub mirror of Valve's main, as Valve's GitLab refuses archive downloads; Io's seven runit commits and one bug fix are the package's patches) | Valve's SteamOS Manager, root half as runit service `steamos-manager`, session half through D-Bus activation; runit service `scx` (linked with a `down` file) for the LAVD scheduler; Io's D-Bus policy (root and `wheel`). Depends on `trace-cmd` for the OLED's Wi-Fi debug mode |
| `linux-neptune` | – | Metapackage for Io's kernel series (7.3: `linux-neptune-73`), with `linux-neptune-headers`, as Void's `linux`; `io-desktop` and the recovery image depend on it |
| `linux-neptune-73` | `linux-integration` (`7.3.9-valve2` with stable 7.3.10 merged in) | Steam Deck kernel: the kernel.org tarball with one patch generated from Valve's tree; configuration in layers (Void, the configuration Valve's package builds from, `config-neptune`, Io's overrides), see [Kernel](Kernel) |
| `linux-neptune-72` | `linux-integration` (7.2.7-valve2, with stable 7.2.11 merged in) | The previous series, kept in the repository and on installed systems as a fallback |
| `deck-firmware` | `linux-firmware-neptune` (files) | Valve's older `amdgpu/vangogh_vcn.bin` and Valve's Realtek Bluetooth firmware, in `/usr/lib/firmware/updates` (the rest comes from Void's `linux-firmware`) |
| `deck-hw-support` | `jupiter-hw-support` 20260807.1 | Polkit helpers (the `steamos-update` helper calls `io-atomupd`'s script, `jupiter-dock-updater` Valve's dock updater), udev rules, hwsupport scripts (automount, trimming, formatting), Valve's cursor theme; automount through `io-detach`, Io's rule hiding the internal SSD, `io-root-disk`; pulls in `udisks2` and the formatting tools |
| `deck-firmware-updaters` | `jupiter-hw-support` 20260930.1 (SteamOS 3.9.3) | Valve's BIOS updater (`jupiter-biosupdate`, BIOS images, Insyde's `h2offt`) and controller updater (firmware, flashing scripts, update splash), `steamos-firmware-update`, `plymouth-wrap`; both run at boot. The controller updater never flashes older firmware over newer |
| `deck-controller-calibration` | `jupiter-hw-support` 20260930.1 (files) | Valve's thumbstick and trigger calibration tools (`thumbstick_cal`, `thumbstick_fine_cal`, `trigger_cal`), run by hand in a terminal; they stop Steam and write the new calibration to the controller |
| `jupiter-dock-updater-bin` | `jupiter-dock-updater-bin` 20261116.01 (Valve's main branch) | Valve's dock firmware updater (`hub_update`, `jupiter-dock-updater.sh`) and the dock firmware, for Steam's dock check and `UpdateDock1` |
| `ec-log` | `ec-log` 0.1 | The Steam Machine's EC console log to syslog, runit service linked with a `down` file, started by SteamOS Manager for Steam's EC logging (`FirmwareDebug1`) |
| `jupiter-hibernate-disable` | `jupiter-hibernate-disable` 0.1 | No hibernation on the Steam Deck (Jupiter, Galileo): a core service writes elogind's drop-in, as Valve's unit does for logind |
| `jupiter-fan-control` | `jupiter-fan-control` | Valve's fan daemon, as a runit service |
| `steamos-powerbuttond` | `steamos-powerbuttond` 4.2 | Power button daemon |
| `steamos-systemreport` | `steamos-systemreport` 1.23 | System report for bug reports (socklog, session logs, xbps) |
| `holo-networkmanager-config` | `holo-networkmanager-config` 1.0 (Valve's main branch) | Valve's NetworkManager defaults: wpa_supplicant as Wi-Fi backend, iwd selectable, IPv6 privacy extensions; without Valve's switch to systemd-resolved. Replaces `steamos-networking-tools`, which kept only Valve's name after SteamOS Manager took over the backend switch |
| `steamdeck-dsp` | `steamdeck-dsp` 1.04 | Speaker and microphone DSP (Faust LV2 plugins), UCM, PipeWire/WirePlumber configuration, the filter chain's own PipeWire instance (on the OLED its own configuration, plus Valve's speaker filter graph and SOF firmware), and Io's WirePlumber script for the ALSA loopbacks (sources and sinks, as on SteamOS 3.8.4); Valve's WirePlumber profile for the Steam Machine, used there only |
| `xdg-desktop-portal-gamescope` | `xdg-desktop-portal-gamescope` 0.1.38 | Portal backend for screenshots and recording in game mode; its `gamescope-portals.conf` puts the holo portal first, as on SteamOS |
| `xdg-desktop-portal-holo` | `xdg-desktop-portal-holo` 0.1.18 | Portal backend for game mode: Settings (color scheme, contrast, accent color), app chooser, e-mail, lockdown; started by D-Bus |
| `steam_notif_daemon` | `steam_notif_daemon` 1.0.1 | Takes desktop notifications in game mode and passes them to Steam |
| `drm_janitor` | `drm_janitor` 0.0.4 ([zzag/drm_janitor](https://github.com/zzag/drm_janitor)) | Resets the display state gamescope leaves behind when game mode ends |
| `gpu-trace` | `gpu-trace` 2.17 ([lostgoat/gpu-trace](https://github.com/lostgoat/gpu-trace)) | Steam's system tracing (developer settings), runit service; daemon log in `/var/log/gpu-trace-daemon.log`; Valve's patch for Linux 7.3 (tracing starts without switching ftrace off) |
| `holo-zram-swap` | `holo-zram-swap` 0.3 | zram swap service with Valve's values, zswap off |
| `holo-earlyoom` | `holo-earlyoom` 1.1 | earlyoom configuration and SteamAppId-aware kill logging |
| `steamos-tuning` | `steamos-customizations-jupiter` 20260827.2 | Sysctls, early HID drivers, NTSync loaded at boot, the Deck's initramfs modules (dracut configuration; the initramfs is rebuilt when they change), Valve's scheduler tunings (debugfs), 1 GiB swap file, suspend-then-hibernate (settings and swap helper), X11 virtual display size, Proton's nice limit, `EDITOR=vim`, `LIBVA_DRIVER_NAME=radeonsi`; Io's own: the hibernation guard, the sleep hook and dracut module for resuming (`io-hibernate`, `io-resume`), and the open-file limit SteamOS gets from systemd |
| `holo-dmi-rules` | `holo-dmi-rules` 1.1 | DMI serial number permissions |
| `holo-fstab-repair` | `holo-fstab-repair` 0.2 | Disables invalid SD card fstab lines ([SteamOS#1208](https://github.com/ValveSoftware/SteamOS/issues/1208)) |
| `steamos-passwd` | `steamos-passwd` | Password setter used by Steam's UI |
| `steam-jupiter` | `steam-jupiter-stable` 1.0.0.85 | Valve's Deck packaging of Steam, replacing Void's `steam`: preinstalled client on the Deck branch, Valve's wrapper, udev rules for input, status LED and wakeup; 32-bit PipeWire with all its plugins |
| `steam-im-modules` | `steam-im-modules` 20240131 | Steam's on-screen keyboard as input method for GTK 3/4 and Qt 5 |
| `steamdeck-kde-presets` | `steamdeck-kde-presets` 3.9.6 | Valve's Plasma defaults: Steam in the desktop, Vapor theme, power and locker settings, KWallet, IBus, *Return to Gaming Mode* |
| `vpower` | `vpower` 1.6.4 | Valve's battery daemon: metrics for Steam, controlled shutdown at 0.5 %. Patched to find the charge limit file |
| `holo-upower-config` | `holo-upower-config` 1.0 | Hands UPower's critical battery action to vpower (with a fix for Valve's `yes`/`true` bug) |
| `holo-sudo` | `holo-sudo` | Valve's sudoers files: `wheel`, `sudo`, `no-fqdn` |
| `holo-realtek-firmware-toggles` | `holo-realtek-firmware-toggles` 1.4 | Valve's toggles for Realtek rtw89 USB Wi-Fi sticks |
| `jupiter-firewall` | `jupiter-firewall` 0.1 | Valve's firewall rules, with ufw and `plasma-firewall` (Void has no firewalld); runit service |
| `cecd` | `cecd` 0.3.0 | Valve's HDMI-CEC daemon; group rules for `/dev/cec*` and `/dev/uinput` |
| `cec-audio-control` | `cec-audio-control` 0.1.0 | TV volume and mute over HDMI-CEC for PipeWire |
| `steamos-devkit-service` | `steamos-devkit-service` 0.20250916.0 | Service for the SteamOS Devkit Client; mDNS through Avahi (patch); runit service |
| `ibus-table-cangjie-lite` | `ibus-table-cangjie-lite` 1.8.8 (Valve's fork of ibus-table-chinese) | CangJie and Quick tables for Steam's keyboard, trimmed to the characters Noto Sans CJK can show |
| `ibus-anthy-holo` | `ibus-anthy` 1.5.14 (Valve's fork) | Japanese input for Steam's keyboard, with the settings Steam writes; replaces Void's `ibus-anthy` |
| `gamescope-wsi` (published as `gamescope-wsi-32bit`) | gamescope 3.17.0 (SteamOS: `lib32-gamescope`) | gamescope's Vulkan WSI layer for 32-bit games (frame limiter, bypass, HDR), built for i686; only the layer, not gamescope |
| `ttf-twemoji-default` | `ttf-twemoji-default` 13.1.0 (Valve's build of Fedora's Twemoji) | SteamOS's emoji font: colour bitmaps, without the glyphs for digits, `#`, `*`, space, © and ® (so plain text never falls back to emoji), and a fontconfig file that makes it the emoji font for everything |
| `wireless-domain-setter` | `wireless-domain-setter` 1.2 (holo-3.9) | Copies a self-managed Wi-Fi card's regulatory domain (the OLED's ath11k) to the kernel, for cards that follow the global domain; runit service on every model; on the LCD it ends at once (only reloads the driver of Valve's USB streaming dongle if that is plugged in) |
| `galileo-mura` | `galileo-mura` v0.20 (jupiter-3.9) | The Steam Deck OLED's mura correction: reads the panel's factory data (setuid extractor) or downloads it once and hands it to gamescope; started in game mode on the OLED only |

## From elsewhere

| Package | Upstream | Contents |
|---|---|---|
| `rnnoise-ladspa` | [werman/noise-suppression-for-voice](https://github.com/werman/noise-suppression-for-voice) 1.10 | RNNoise LADSPA plugin for `steamdeck-dsp`'s filter chain |
| `steam-web-debug-portforward` | Io, after Valve's `jupiter-legacy-support` | Steam's CEF debugging port on the network (8081 → 8080), runit service with `socat`; paused while `io-changelog` runs |
| `pyzy` | [openSUSE/pyzy](https://github.com/openSUSE/pyzy) 1.1 (Valve's source archive) | Pinyin and Bopomofo conversion library for `ibus-pinyin` |
| `ibus-pinyin` | [ibus/ibus-pinyin](https://github.com/ibus/ibus-pinyin) 1.5.1 | The *pinyin* and *bopomofo* engines Steam's keyboard asks for (Void's `ibus-libpinyin` has other engine names) |
| `ibus-table` | [kaio/ibus-table](https://github.com/kaio/ibus-table) 1.17.19 | Engine for table-based input methods (CangJie, Quick) |
| `python3-progressbar2` | [progressbar2](https://pypi.org/project/progressbar2/) 4.6.0 | Progress bars for Valve's controller updater (Void only has the old `progressbar` 2.5) |

## Overlay packages

Void packages with Io's (Valve's) patches, generated at build time from
Void's current template and published as `<name>-holo`, replacing Void's
package (see [Building](Building) and [Deviations](Deviations), *Io
overlay*). They live in io-packages' `overlay/`, not in `srcpkgs/`.

| Package | Replaces | Patches |
|---|---|---|
| `MangoHud-holo`, `MangoHud-mangoapp-holo` | `MangoHud`, `MangoHud-mangoapp` | mangoapp draws once per game frame |
| `NetworkManager-holo`, `libnm-holo`, `NetworkManager-devel-holo` | Void's NetworkManager packages | Wi-Fi after resume scans the last frequency first, all channels at once when the network is not there; no false address conflict between Wi-Fi and the dock's Ethernet in the same network (ARP flux); `wheel` may save networks for all users without a password, as on SteamOS (`polkit_noauth_group`) |
| `bluez-holo`, `libbluetooth-holo`, ... | Void's bluez packages | LE resolving list fix, Switch Pro Controller |
| `kwin-holo`, `kwin-devel-holo` | `kwin`, `kwin-devel` | Current brightness at start, Steam's keyboard past the input method, two input start-up fixes from kwin master (crash, lost switch state) |
| `plasma-workspace-holo` (and `kworkspace-holo`, `plasma-workspace-x11-holo`, `plasma-workspace-devel-holo`), `plasma-desktop-holo` | `plasma-workspace` and its subpackages, `plasma-desktop` | On-screen keyboard in the lock screen (Valve's Qt Virtual Keyboard patches for Plasma 6.8) |
| `xorg-server-xwayland-holo` | `xorg-server-xwayland` | Text from Steam's keyboard as keysyms over libei |
| `wpa_supplicant-holo` | `wpa_supplicant` | WPA3 wrong-password detection, fewer rescans after resume (hostap's merged commits), WNM/MBO and some of Valve's other build options |
| `iwd-holo` | `iwd` | Valve's scanning and connecting fixes |
| `python3-hid-holo` | `python3-hid` | pyhidapi 1.0.6 (`BusType`), as Valve's controller updater needs |
| `elogind-holo`, `libelogind-holo`, `elogind-devel-holo` | Void's elogind packages | The runit service skips logind's swap size check for hibernation, as Valve's logind drop-in does; elogind's fix for the crash of its shutdown and reboot helper (`e-poweroff`, `e-reboot`), from elogind main |
| `mesa-holo`, `mesa-dri-holo`, `mesa-vulkan-radeon-holo`, ..., and their `-holo-32bit` packages | Void's Mesa packages, 64 and 32 bit | Steam's frame limit for OpenGL, RADV's explicit VM sync and batched sparse binding, per command buffer BO tracking for gamescope, game fixes |
| `xdg-desktop-portal-kde-holo` | `xdg-desktop-portal-kde` | Steam shares the screen in the desktop without Plasma's dialog (Valve's patch), recognised by its client binary without systemd |
| `plymouth-holo`, `plymouth-data-holo`, `plymouth-devel-holo` | Void's Plymouth packages | Splash kept until game mode (no black gap), TV and update splash, HDR metadata cleared on HDR10 displays only (Valve's 15 patches); initramfs rebuilt on update |
| `orca-holo` | `orca` | Settings reloaded and speech stopped on SteamOS Manager's signals instead of a restart (Valve's 3 patches) |

## Upstream sources

Valve's source mirror is
`steamdeck-packages.steamos.cloud/archlinux-mirror/sources/`, split into
`jupiter-main` (device-specific) and `holo-main` (the general OS layer).
The former GitLab mirror at `gitlab.com/evlaV` was shut down in August
2025; `github.com/evlaV` succeeds it. Existing distfile URLs still resolve,
but new versions should come from Valve's own mirror.

`pkgcheck.sh` fetches the listings of `jupiter-main`, `holo-main` and of the
branches of the releases in `RELEASES` (`jupiter-3.9`, `holo-3.9`,
`jupiter-3.10`, `holo-3.10`: the stable release, which still gets point
releases, and the next one; the old one goes when SteamOS has moved on),
keeps the newest version of each package in `docs/`, and reports
what changed since the last run. The release branches are read as well
because a package can arrive there first.

The kernel is not maintained as a fork: Valve's delta is a single patch
against the official tarball. How the patch and the configuration come
about, and what to do on a kernel update, is on [Kernel](Kernel).

What SteamOS 3.9.2 runs of Valve's packages, and what Io has in their place,
is on [SteamOS packages](Valve-Package-Survey).
