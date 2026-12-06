# niri

Version 26.04. Config: `~/.config/niri/config.kdl`. All keybinds are listed in `niri-keybinds.md`.

## Structure

- `config.kdl` is niri's default config, customised. Sections: `input`, `output`, `layout`, `spawn-at-startup`, `window-rule`, `binds`.
- At the bottom it includes DMS-generated files, in this order:
  ```
  include optional=true "dms/outputs.kdl"
  include optional=true "dms/windowrules.kdl"
  include optional=true "dms/binds.kdl"
  include optional=true "dms/input.kdl"
  ```
  Later wins (DMS `binds.kdl`, when not empty, only adds `Mod+Return`, which config.kdl also binds). Inside `input`, most fields merge one by one, but a whole `xkb { }` block **replaces** an earlier one. If DMS ever writes `xkb { … }` into `dms/input.kdl`, your `layout "us-no,no"` disappears. See `dankshell.md`.
- `binds` is laid out by the modifier scheme: navigate, then move (Shift), monitors (Ctrl), workspace (Alt). Each letter bind comes first and carries the `hotkey-overlay-title`. Arrow/Page/Home/End fallbacks follow without titles.
- Where new binds go: app launchers next to `Mod+T` / `Mod+Space` near the top of `binds`; media and hardware keys (`XF86…`) in the media block below; window and layout actions in the section their modifier belongs to. Give every bind the user should discover a `hotkey-overlay-title`.
- Free keys: run `dms keybinds show niri`, or grep the binds, before choosing. As of 2026-10, the free letters with plain Super include `A`, `G`, `N`, `P`, `S`, `X`, `Y`, `Z` (`B` = browser, `E` = file manager). Re-check, since the user changes binds.

## Commands

| Task | Command |
|---|---|
| Validate after every edit | `niri validate -c ~/.config/niri/config.kdl` |
| Reload | automatic on save |
| Active keyboard layout | `niri msg keyboard-layouts` (`*` marks the active one) |
| Monitor names/positions | `niri msg outputs` |
| Run any action | `niri msg action <action>` |
| Binds as DMS sees them | `dms keybinds show niri` |

`niri validate` does **not** catch duplicate keys: the same key bound twice is valid, and one of them silently loses. After editing binds, check:

```bash
grep -hE '^\s*(Mod|Super|Alt|Ctrl|Shift|Print|XF86)\S*\s' ~/.config/niri/config.kdl ~/.config/niri/dms/binds.kdl \
  | awk '{print $1}' | sed 's/^Super+/Mod+/' | tr A-Z a-z | sort | uniq -d
```

`Mod` = Super here.

## Gotchas

- **Binds match the keysym in the *active* layout.** The user switches between us-no and Norwegian (`Alt+Space`). On Norwegian:
  - `/` is Shift+7, so `Mod+Shift+Slash` can't be reached. `Mod+Alt+H` is the layout-neutral help bind.
  - `[`, `]` and `=` are AltGr/Shift combos, so `Mod+BracketLeft/Right` and `Mod+Equal` can't be reached.
  - `+` and `-` are their own keys (`Plus`, `Minus`).
  
  Letters, digits, Space, Comma and Period behave the same in both layouts. When adding a bind on a symbol key, consider a letter instead, or an extra bind for the Norwegian keysym.
- **Right Alt is AltGr** in both layouts (æøå), so `Alt+…` binds only fire with left Alt.
- **xkb layout switching:** use niri's `switch-layout` bind (`Alt+Space`), not an xkb `grp:` option. Having both makes one key switch twice.
- **HHKB:** arrows, PageUp/Down and Home/End need Fn. Prefer letter keys. The HHKB never sends Fn itself (see `hhkb.md`).
- **`playerctl` is not installed.** Media binds use `dms ipc call mpris playPause|next|previous|stop`.
- Nothing is spawned at startup for the bar: DMS runs from its systemd user service `dms.service` (`WantedBy=graphical-session.target`), which the dotfiles role enables.

## Default apps

Launch the user's default app through xdg instead of naming a program, so the bind follows the default: browser `gtk-launch "$(xdg-settings get default-web-browser)"`, file manager `xdg-open ~` (handler for `inode/directory`). Defaults live in `~/.config/mimeapps.list`; see the "Default apps" section in `niri-keybinds.md`.

## Look

- Focus ring is on (yellow `#ffd75f`, width 4); border and shadow are off. niri draws the ring as a solid rectangle *behind* the window, so a translucent window (e.g. Alacritty with `opacity < 1`) gets a yellow tint over it. `prefer-no-csd` makes niri draw it around windows that drop their decorations instead.
- `prefer-no-csd` is on: apps that support server-side decorations drop their title bars (niri draws none). GTK/libadwaita apps keep their header bars, since GTK ignores this.
- DMS also writes `dms/colors.kdl`, `layout.kdl`, `alttab.kdl`, `cursor.kdl`, `wpblur.kdl`, but `config.kdl` doesn't include them, so they have no effect.

## Input

- Keyboard: `layout "us-no,no"` (custom us-no first), `numlock`. DMS adds `track-layout "global"` and `repeat-rate 40`.
- Mouse: owned by DMS (`mouseAccelProfile`/`mouseAccelSpeed` in `~/.config/dms/settings.json`, currently flat, -0.3). DMS writes only `mouse { }` to `dms/input.kdl`; config.kdl sets no pointer settings.
- **Mouse settings ignored?** Check the device: `udevadm info /dev/input/eventN | grep ID_INPUT_`. If `ID_INPUT_TRACKBALL=1`, niri uses its `trackball { }` section, which DMS doesn't write. The Compx 2.4G receiver (25a7:fa61, used by many cheap mice) is listed as a trackball in systemd's `70-mouse.hwdb`. `files/udev/71-compx-mouse.rules` clears that flag, installed by `tasks/install_udev_rules.yaml` (`just apply`, sudo). For another mislabelled mouse, add its vendor/product IDs to that rule. Find a device's event number in `/proc/bus/input/devices`.
- Touchpad (DMS): tap, natural-scroll, dwt.
