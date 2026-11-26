# Minimal Ironbar for Hyprland

The configuration used by the running panel: workspace buttons, a centred
16 px focused-app icon, keyboard layout, tray, conditional battery and clock.
The requested height is 24 px; GTK padding and minimum sizes make the current
panel 41 px tall. The palette and module spacing are preserved.

![Current panel](preview.png)

## Requirements

- Hyprland; the current audit used **0.57.2 with Lua configuration**.
- Ironbar **0.20.0-pre**, based on commit
  `ecc4163b2aea234c0bc87a16965887aa4c58806d`, with the included compatibility
  patches. The installed Arch package is `ironbar-git 0.19.1.r16.gecc4163-2`.
  A stock 0.19.x build is not a verified substitute for Hyprland 0.57.
- GTK 4 and gtk4-layer-shell (GTK 4.24.1 was used in this audit).
- JetBrainsMono Nerd Font and an icon theme providing application icons.
- UPower and the system D-Bus for battery data; session D-Bus for tray items.
- `/bin/sh`, `ls` and `grep` for the battery visibility condition.

There are no external runtime scripts. Built-in modules handle clicks and
subscriptions. The battery condition runs every five seconds; it hides the
module when `/sys/class/power_supply` has no entry starting with `BAT`.

## Installation

Back up your existing configuration first. Copy **both CSS files**, preserving
the theme directory:

```sh
git clone https://github.com/CEHZOI/ironbar-hyprland-minimal.git
cd ironbar-hyprland-minimal
mkdir -p ~/.config/ironbar/themes/main
cp config.json style.css ~/.config/ironbar/
cp themes/main/colors.css ~/.config/ironbar/themes/main/
ironbar -vv --config ~/.config/ironbar/config.json
```

`-vv` validates configuration and stylesheet paths; it does not parse GTK CSS
or prove that a running panel works. See [the audit](AUDIT.md) for checks and
limitations, and [patch build instructions](patches/README.md) for the pinned
Hyprland compatibility build.

Start one Ironbar instance from your Hyprland startup configuration. For a Lua
configuration using the current `hl` API:

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd("ironbar --config ~/.config/ironbar/config.json")
end)
```

For a legacy text configuration, the corresponding line is:

```ini
exec-once = ironbar --config ~/.config/ironbar/config.json
```

Choose the form supported by your Hyprland configuration. If Ironbar is
already started by a service or another startup entry, use that existing
mechanism to avoid a duplicate panel. Restart only Ironbar after installing
the patched binary; a full Hyprland restart is unnecessary.

## Behaviour

- Workspaces: favourites `~`, `1`–`5`, sorted by index; `special:magic` hidden.
  Clicking a button focuses its workspace. White underline marks focus;
  another button's hover underline is grey.
- The named `~` entry is a display name. In the audited session its actual
  address is `home`. The included patch dispatches the actual address.
  The configuration does not create or define this workspace in Hyprland.
  Remove `~` from `favorites` if you do not use it.
- Centre: app icon only; no title and no empty pill on an empty workspace.
- Keyboard: layout only, `English*` → `us`, `Russian*` → `ru`.
  Clicking requests the next layout on Hyprland's main keyboard.
- Tray: default primary action on left click, menu on right click, no middle
  click action. Available actions depend on each tray application.
- Clock and battery buttons open their built-in popups. Clock uses local time;
  the default popup includes seconds, so the clock controller updates each second.
- No custom scroll commands are configured. Calendar navigation uses GTK's
  built-in controls.

Edit `themes/main/colors.css` for colours and `style.css` for spacing and
appearance. The scoped focus selectors are intentional: workspace buttons
and the focused-app module share the `.focused` class.
