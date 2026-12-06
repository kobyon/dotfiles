# Terminal: Alacritty + Neovim

## Alacritty

- `~/.config/alacritty/alacritty.toml` is **not tracked** (plain folder, not linked). It imports `dank-theme.toml`, which DMS generates; don't edit that file.
- Shell: `/usr/bin/zsh -l`.
- Window: fully opaque (no `opacity` line) and `decorations = "None"` (no title bar).
- OSC 52 copy is on by default (`terminal.osc52 = "OnlyCopy"`), so a program in the terminal (including nvim over SSH) can write to the system clipboard. No config needed.

## Neovim

- Config: `files/nvim/init.vim` (linked to `~/.config/nvim`). Plugins via vim-plug; `plugged/` and `autoload/` are gitignored.
- Clipboard: `set clipboard+=unnamedplus`, so every yank/delete/put uses the `+` register (system clipboard).
- nvim needs an external clipboard tool. On niri (Wayland) that must be **`wl-clipboard`** (`wl-copy`/`wl-paste`). Without it nvim falls back to `xclip`, which only writes the X clipboard of `xwayland-satellite`, so yanks don't reliably reach Wayland apps.
  - Install: `sudo apt install wl-clipboard` (system package; the dotfiles role runs without sudo, so it doesn't install it).
  - Check: `:checkhealth provider` → Clipboard should say `wl-copy`.
- Over SSH there is no `wl-copy` on the remote; nvim ≥ 0.10 uses OSC 52 there automatically, and Alacritty passes it to the clipboard.
