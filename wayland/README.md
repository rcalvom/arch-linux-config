# Wayland / Hyprland Notes

**Last updated:** 2026-07-17

This folder records the active Wayland/Hyprland setup used by the installer. Qtile remains only as a legacy reference outside this path.

## Current scope

- Hyprland session as the primary desktop target.
- Waybar as the status bar.
- Rofi as the app launcher.
- Calcurse for persistent local TODOs and notes, with a disposable Google Calendar event view.
- Wdisplays for one-off graphical output adjustments.
- Firefox and Thunderbird with square browser chrome.
- Yazi as terminal file manager.
- Ubuntu as the preferred UI font, with Noto fallback for missing glyphs.

## Installed packages

See `packages/desktop.txt`.

Important packages added/used:

- `hyprland`
- `hyprpaper`
- `hyprlock`
- `hyprsunset`
- `fprintd` (optional `fingerprint` extra; no automatic enrollment or authentication changes)
- `waybar`
- `mako`
- `wdisplays`
- `wl-clipboard`
- `rofi`
- `calcurse`
- `xournalpp`
- `rnote`
- `thunderbird`
- `yazi`
- `noto-fonts`
- `noto-fonts-cjk`
- `noto-fonts-emoji`
- `noto-fonts-extra`
- `ttf-ubuntu-font-family`
- `ttf-ubuntu-mono-nerd`
- `ttf-nerd-fonts-symbols`
- `grim` / `slurp`
- `python`
- `brightnessctl`
- `playerctl`
- `impala`
- `bluetui`
- `polkit-kde-agent`
- `xdg-desktop-portal-hyprland`

## Hyprland

Hyprland 0.55+ uses the Lua configuration:

```text
wayland/hypr/hyprland.lua
```

Live locations:

```text
~/.config/hypr/hyprland.lua
```

Notes:

- `hyprland.lua` is the single deployed source of session behavior.
- `hyprland.conf` remains only as a legacy Hyprland 0.54-and-older reference.
- Program commands are centralized near the top of the Lua config.

Current important program variables:

```lua
local terminal    = "alacritty"
local fileManager = "alacritty -e $HOME/.local/bin/yazi"
local menu        = "rofi -show drun"
local browser     = "$HOME/.local/bin/archcfg-firefox"
local displayMenu = "$HOME/.local/bin/hypr-display-menu"
local audioSelector = "$HOME/.local/bin/hypr-audio-selector"
```

### Drawing tablet

The mapping below is personal and requires `--hardware-profile ricardo` in the
installer or `apply-config.sh`. It lives in `hardware/ricardo/hardware.lua`;
generic installations keep the compositor's tablet output defaults.

The One by Wacom Small CTL-472 uses the in-kernel `wacom` HID driver and Hyprland's native Wayland tablet support. Its full 16:10 active area is mapped to the laptop's 16:10 `eDP-1` display, avoiding coordinate distortion when external monitors extend the desktop. Pressure range, orientation, and active area remain at their hardware defaults; stylus button behavior is left to each drawing application. Xournal++ provides page-based handwriting and PDF annotation, while Rnote provides a flexible canvas for sketches and diagrams.

`libinput` and `libwacom` provide the required userspace support. Do not install `xf86-input-wacom` or use `xsetwacom` for this native Wayland session; those target X.Org. `libinput-tools` and `wev` are optional diagnostics, not runtime requirements.

Important bindings:

```text
SUPER + Return -> Alacritty
SUPER + Space   -> Rofi launcher
SUPER + B      -> Firefox
SUPER + E      -> Alacritty running Yazi
SUPER + A      -> Rofi audio input/output selector
SUPER + P      -> Rofi display mode/profile selector
SUPER + Shift+P -> pseudo-tile active window
SUPER + C      -> Alacritty running the Calcurse Google Calendar view
SUPER + W/Q    -> close active window
SUPER + L      -> Hyprlock
CTRL + ALT + Delete -> Rofi session menu
SUPER + Tab / SUPER + Shift+Tab -> toggle Monocle / Master layout
ALT + Tab / ALT + Shift+Tab -> next / previous window in the current layout
CTRL + Tab / CTRL + Shift+Tab -> application tabs, including Firefox
SUPER + CTRL + Tab / SUPER + CTRL + Shift+Tab -> next / previous window in the current layout
SUPER + R      -> Hyprsunset 3500K
SUPER + Shift+R -> disable Hyprsunset manually
SUPER + Shift+Q -> exit Hyprland
SUPER + Escape -> Hyprlock
ALT + 1..9     -> bring the selected workspace to the focused monitor
ALT + Ctrl+1..9 -> move the active window without following it
```

Yazi is terminal-based, so the file manager command is:

```bash
alacritty -e ~/.local/bin/yazi
```

## Application profiles

Firefox and Thunderbird use versioned profile templates under `packages/`. Their `archcfg-*` launchers first update an existing default profile, or create a deterministic profile for a new user. This keeps userChrome customizations independent from browser package updates.

Firefox starts through `archcfg-firefox` from the `SUPER + B` binding. Its browser chrome hides client window controls and the Tab List button, with square tabs, controls, and panels. Thunderbird applies the equivalent titlebar customization through `archcfg-thunderbird`.

Calcurse, Vdirsyncer, and VS Code settings are also versioned under `packages/`. VS Code remains an optional AUR application and is not included in the live ISO.

## Monitor layout

`hypr-display-layout` reacts to Hyprland monitor add/remove and configuration-reload events. Generic installations discover outputs automatically; the personal `--hardware-profile ricardo` opt-in supplies the Dell/Lenovo layouts below, matched by physical description prefixes rather than transient dock connector names. The selected mode/profile is stored in `~/.local/state/archcfg/display-layout.json` and reconciled after those events.

```text
[ Dell P2419H ][ Dell P2422H ]
     [ Lenovo laptop panel ]
```

Extend mode places the laptop panel at `0x0`, then each external display immediately to the right of the previous output. The `Dock - 3 displays` profile retains its dedicated layout with the laptop panel centered below the two Dell displays. When no valid saved selection exists, the controller defaults to generic Extend, not `Desk - 3 displays`. Named profiles require the personal opt-in; an unavailable saved profile falls back to Extend without replacing the saved choice.

`Desk - 3 displays` maps Dell P2422H `HDFJ5V3` to the left of the laptop panel and Dell P2422H `H3G8XB3` to its right. It matches the monitors by their physical descriptions rather than transient connector names.

`SUPER + P` opens a compact Rofi picker with two tabs:

```text
Modes    -> Single monitor, Extend displays, Mirror / Duplicate
Profiles -> Dock - 3 displays
          Desk - 3 displays
```

Single monitor opens an output picker and disables the other connected outputs. Extend displays persists a generic horizontal layout independently from the named profiles. Mirror / Duplicate first selects a source, then one target or all other connected outputs. The Profiles tab only lists layouts compatible with the connected physical displays. The controller selects a common available mode before mirroring; if a saved profile or mirror source is unavailable later, it falls back to a safe extended layout. A newly connected monitor waits briefly for DRM modesetting, then reconciles the saved selection without replacing it. The `Dock - 3 displays` profile restores the layout shown above.

Manual changes through Wdisplays remain in effect until the next display-menu action, monitor hotplug event, configuration reload, or Hyprland session start.

Snapshot:

```text
wayland/bin/hypr-display-layout
wayland/bin/hypr-display-menu
```

Live location:

```text
~/.local/bin/hypr-display-layout
~/.local/bin/hypr-display-menu
```

## Autostart / session helpers

The Lua config starts these session helpers:

```text
waybar
mako
hyprpaper
hypr-display-layout
hypridle
polkit-kde-authentication-agent-1
Click the Waybar network module to open Impala when Wi-Fi interaction is needed.
```

The installer config starts `waybar` and also bootstraps the Hyprsunset schedule at session start.

## Hyprsunset / redshift equivalent

Wayland does not use classic `redshift` here. The current equivalent is **Hyprsunset**.

If Redshift was previously enabled for a legacy X11 session, disable its user service before using Hyprsunset:

```bash
systemctl --user disable --now redshift.service
```

Config/script snapshots:

```text
wayland/bin/hyprsunset-set
wayland/bin/hyprsunset-apply-current
wayland/systemd/user/hyprsunset-day.service
wayland/systemd/user/hyprsunset-day.timer
wayland/systemd/user/hyprsunset-night.service
wayland/systemd/user/hyprsunset-night.timer
```

Live locations:

```text
~/.local/bin/hyprsunset-set
~/.local/bin/hyprsunset-apply-current
~/.config/systemd/user/hyprsunset-day.service
~/.config/systemd/user/hyprsunset-day.timer
~/.config/systemd/user/hyprsunset-night.service
~/.config/systemd/user/hyprsunset-night.timer
```

Schedule configured:

```text
18:30-07:30 -> warm filter, 3500K
07:30-18:30 -> identity / no filter
```

Enabled user timers:

```text
hyprsunset-day.timer
hyprsunset-night.timer
```

The Lua config also runs this at Hyprland start:

```lua
systemctl --user start hyprsunset.service
~/.local/bin/hyprsunset-apply-current
```

`hyprsunset-set` waits for Hyprsunset's IPC socket before it sends a color request; it does not use a fixed service-start delay.

Manual controls:

```text
SUPER + R       -> warm filter, 3500K
SUPER + Shift + R -> identity / no filter
```

## Hyprpaper / wallpaper

Snapshot:

```text
wayland/wallpapers/wallpaper.png
```

The wallpaper is copied to `~/Pictures/wallpaper2.png` and loaded through Hyprpaper using `wayland/hypr/hyprpaper.conf`.

## Hyprlock

Snapshot:

```text
wayland/hypr/hyprlock.conf
```

Hyprlock preserves the session and uses the managed wallpaper behind a 94% x 94% black panel at 80% opacity, with 3% margins and a 2 px blue border matching GRUB. UbuntuMono Nerd Font renders a bold cyan `Session locked` heading, a larger white clock, and a separate full English date without blur or animations. Keyboard-layout and Caps Lock hints are omitted. Password/PAM authentication and the four-second failure display are unchanged. The native `auth.fingerprint.enabled` setting defaults to false; existing fingerprint hosts must retain their opt-in when adopting the visuals. Native fingerprint prompts and failures have separate lines below the field. See [lock-screen design and review](../docs/lock-screen.md) for real VM captures, fingerprint limitations, the observed post-resize error-text issue, and safe manual adoption; see `docs/perfiles-portables.md` for enrollment and recovery limits.

Bound in Hyprland as:

```text
SUPER + L / SUPER + Escape -> hyprlock
CTRL + ALT + Delete -> lock screen, suspend, log out, or power off
```

Hypridle turns displays off after five minutes of inactivity and requests a Hyprlock session lock after ten minutes. It honors D-Bus, systemd, and Wayland idle inhibitors, so supported video playback does not trigger either timeout. It does not suspend the system for ordinary idle time; it only delays system sleep until Hyprlock confirms the Wayland session is locked, covering the Suspend menu action and closing the laptop lid. The Suspend menu row uses a local moon icon so it remains visible without relying on the installed icon theme.

## Zoom

Zoom runs through XWayland and opens separate top-level windows for meeting controls and dialogs. Hyprland floats and centers all windows whose initial class is `zoom`, preventing them from changing the tiling layout. Zoom's Mini Window is disabled in `~/.config/zoomus.conf`.

## Mako notifications

Snapshot:

```text
wayland/mako/config
```

Current styling:

```text
font=UbuntuMono Nerd Font 12
default-timeout=5000
output=eDP-1
border-size=2
border-color=#033e8c
background-color=#000000cc
text-color=#d6d6d6
progress-color=#20a5ba
```

## Calendar

Calcurse opens the Google Calendar mirror with persistent local TODOs in Alacritty through the familiar binding:

```text
SUPER + C -> alacritty -e archcfg-calcurse-google
```

The launcher displays concise synchronization status, refreshes the local mirror with Vdirsyncer, and fingerprints the mirrored `.ics` files. It rebuilds the separate Calcurse profile only when that fingerprint changes; otherwise it reuses the last verified generation. The temporary session links its TODO file to the normal local Calcurse data and preserves TODO notes, while any changes to Google appointments are discarded. Routine synchronization details remain hidden.

`archcfg-calcurse-google-refresh.timer` updates the mirror every five minutes and restarts the reminder daemon. The daemon reads the complete generated appointment database with a 15-minute warning setting, but the helper queries only the next appointment with `calcurse --next`. Simultaneous appointments can be omitted, and appointments less than 15 minutes apart may be announced late; a reminder for every appointment is not guaranteed. A persistent hash suppresses repeats of the last notified occurrence. Calendar notifications remain visible until dismissed with a left click. Google and imported Outlook calendars do not consistently expose inherited alarms, while all-day events and TODOs do not have timed daemon reminders. Separately, local Calcurse shows a generic appointment alert directing you to its running session, without querying potentially stale on-disk appointment details.

## Screenshots

Uses `grim`, `slurp`, and `wl-copy`.

Bindings in Lua config:

```text
Print                -> save full screenshot to ~/Pictures/screenshots
Ctrl + Print         -> copy full screenshot to clipboard
Shift + Print        -> select area and save to ~/Pictures/screenshots
Ctrl + Shift + Print -> select area and copy to clipboard
```

## Screen sharing

`xdg-desktop-portal-hyprland` remains the ScreenCast backend. Its default Qt picker is replaced with `hypr-share-picker`, a Rofi-based custom picker that preserves screen, window, and region selection while using the desktop launcher theme.

Snapshots:

```text
wayland/hypr/xdph.conf
wayland/bin/hypr-share-picker
wayland/rofi/share-picker.rasi
wayland/rofi/share-picker-icons/
wayland/systemd/user/xdg-desktop-portal-hyprland.service.d/share-picker.conf
```

The service drop-in adds `~/.local/bin` to the portal backend's PATH so the picker is resolved without hard-coding a username.
`share-picker.rasi` imports the normal Rofi theme, but makes only the share picker compact. Its rows use white SVG icons for screens and regions. Window rows resolve their application icon from desktop-entry metadata and fall back to the white window icon when no match exists.

## Waybar

Config snapshots:

```text
wayland/waybar/config.jsonc
wayland/waybar/style.css
wayland/bin/hypr-waybar-start
```

Live locations:

```text
~/.config/waybar/config.jsonc
~/.config/waybar/style.css
~/.local/bin/hypr-waybar-start
```

Current Waybar settings:

```jsonc
"height": 28
```

```css
font-size: 14px;
```

Current modules:

- left: nine Qtile-style workspaces
- center: empty; to restore the window title, set `modules-center` to `["hyprland/window"]`
- right: volume, backlight, network SSID, battery, clock, tray

Click the network indicator to open Impala or the clock to open the same
Calcurse calendar as Super+C. Both use the default arrow cursor.

`hypr-waybar-start` waits for the Wayland socket and a non-empty Hyprland monitor list before it starts Waybar. `waybar.service` supervises that launcher with `Restart=always`, so a bar that exits during an output reconfiguration is recreated without a new login.

Waybar's native `hyprland/workspaces` module shows buttons 1–9 on every output,
including empty workspaces. In order: Console, Agents, Firefox, Development,
File Explorer, Mail, Messages, Entertainment, and Others. The active button is
blue; other visible, occupied and empty workspaces retain distinct styles.
`move-to-monitor` brings the selected workspace to the current monitor, like
Alt/Super+1..9. This requires a Waybar build supporting Hyprland's Lua
dispatcher. Verified with Arch `waybar 0.16.0-3` and Hyprland 0.57.2: all three
outputs showed nine buttons, and clicking a workspace visible on another output
swapped the two displayed workspaces.

The module consumes compositor events directly. There is no per-workspace
shell command, Python watcher, cache initialization or signal-based refresh.
When migrating a running session, apply the Waybar config/CSS and the updated
Hyprland config and Waybar launcher, then restart the user Waybar service.
An old watcher already running must exit (or log out once); reloading Hyprland
alone does not stop it.

The clock shows the localized textual date (`%A, %d %B %Y`) and refreshes every second so its seconds stay current.

The native `battery` module autodetects system batteries and checks their state every 15 seconds; it stays hidden when none are found. While discharging, it turns yellow at 20% or below and red at 10% or below. Waybar sends a normal `Battery low` notification at 20% and a critical `Battery critical` notification at 10%; both expire after five seconds. The events re-arm after charging or plugging in, while restarting Waybar below a threshold can send that threshold's notification again. `libnotify` provides `notify-send` and Mako displays the notifications. Backlight detection is also native, without a GPU-specific device name. See [desktop hardware defaults](../docs/desktop-hardware.md) for selection and testing limits.

To reload Waybar manually:

```bash
pkill waybar && waybar &
```

## Rofi

Rofi is the application launcher and preserves the Qtile `SUPER + M` workflow:

```bash
rofi -show drun
```

`SUPER + A` opens `hypr-audio-selector` with the same compact Rofi theme as the screen-share picker. Its bottom mode switcher exposes Output and Input in one picker, so switching categories does not open a second dialog. It queries `pactl` when opened, so a TV or HDMI output appears as soon as WirePlumber exposes it, while unavailable analog jacks stay hidden. Selecting an item changes only the corresponding default device; active application streams are not moved.

## Yazi

Installed package:

```text
yazi
```

Binary locations:

```text
/usr/bin/yazi
/usr/bin/ya
```

Config snapshot:

```text
packages/yazi/
```

Live location:

```text
~/.config/yazi/
```

Yazi uses a three-pane layout, natural sorting with directories first, and the same transparent blue/cyan palette as Neovim. Text files open in Neovim; PDFs and media open in Evince and mpv. PDF, Office, and OpenDocument previews are rendered as text in the preview pane.

`packages/yazi-launcher/yazi` is installed as `~/.local/bin/yazi` and is the command used by `SUPER + E`. It intentionally makes Yazi select its native Chafa fallback rather than the Überzug++ Wayland overlay. Alacritty has no image protocol and Überzug++ flickers with this transparent Hyprland session; Chafa displays stable, colored Unicode-block image previews directly in the right pane. This is not pixel-exact rendering, but avoids external overlay windows. Invoking `/usr/bin/yazi` directly bypasses the launcher and may reintroduce the flicker.

Useful bindings:

```text
g h          -> Home
g d / g D    -> Documents / Downloads
g p / g m    -> Pictures / Music
g v          -> Videos
g c          -> ~/.config
g r / g a    -> repositories / this Arch configuration repository
g t          -> /tmp
g f          -> find files, including hidden files except .git
g /          -> search file contents with ripgrep
```

The `y` Zsh function starts Yazi and changes the parent shell into the directory selected on exit. Use `yazi` directly when that directory change is not needed; shell sessions whose `PATH` does not include `~/.local/bin` can invoke `~/.local/bin/yazi` explicitly.

## Font fallback

Config snapshot:

```text
wayland/fontconfig/conf.d/99-ubuntu-fallback.conf
```

Live location:

```text
~/.config/fontconfig/conf.d/99-ubuntu-fallback.conf
```

Goal:

- Keep `Ubuntu` as the preferred UI font.
- Use Noto only when Ubuntu lacks glyphs.

Fallback order configured for `Ubuntu` and `sans-serif`:

1. Ubuntu
2. Noto Sans Symbols 2
3. Noto Sans Symbols
4. Noto Sans CJK SC
5. Noto Sans CJK TC
6. Noto Sans CJK JP
7. Noto Sans CJK KR
8. Noto Color Emoji
9. Noto Sans

Validation after setup:

```text
Ubuntu normal -> Ubuntu-R.ttf: "Ubuntu" "Regular"
Symbol ⮜     -> NotoSansSymbols2-Regular.ttf: "Noto Sans Symbols 2" "Regular"
Chinese 你   -> NotoSansCJK-Regular.ttc: "Noto Sans CJK SC" "Regular"
Emoji 😀     -> NotoColorEmoji.ttf: "Noto Color Emoji" "Regular"
```

To refresh fontconfig cache:

```bash
fc-cache -f
```

Restart affected apps after font changes: terminal, Waybar, browser, launchers, etc.

## Design preference / maintenance note

Keep configs close to upstream/default structure when possible.

In particular:

- Prefer changing centralized variables such as `terminal`, `fileManager`, `menu`, and `browser`.
- Avoid adding duplicate override variables such as separate `gingerFileManager` values unless there is a clear reason.
- Avoid duplicate binds for the same key, especially `SUPER + E`.
