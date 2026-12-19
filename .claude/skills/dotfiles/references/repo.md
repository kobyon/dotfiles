# The dotfiles repo

- Checkout: `~/projects/dotfiles` on this host (remote `git@github.com:kobyon/dotfiles.git`, private). On other hosts it can live anywhere; find it with `readlink -f ~/.config/niri`.
- The repo root is an **Ansible role**. `dotfiles.yaml` runs it against localhost. The link tasks only touch `$HOME`; the package tasks use `become` (pacman), so `just apply` asks for the sudo password.
- `files/<program>/` holds static config, **one folder per program**, linked whole: `~/.config/niri` → `<repo>/files/niri`. Editing a live file edits the repo, so there is no copy step.
- **The repo contains no symlinks.** Every link is an entry in `dotfiles_links` (`defaults/main.yaml`): `{ src: <path under files/ or absolute>, dest: <path under $HOME> }`.
- `home/` is the old `$HOME`-mirror config, kept for reference and **not deployed**. Don't edit it for live changes.
- Retired: the bare repo (`~/.local/share/dotfiles/git.retired`), the `dotfiles` alias, `just dot-pull`, and all git submodules.

## Current links

| dest (`$HOME`) | src (`files/`) |
|---|---|
| `.config/niri` | `niri` (config.kdl; `dms/` inside is local, not tracked) |
| `.config/xkb` | `xkb` (us-no layout) |
| `.config/shell`, `.profile`, `.zprofile` | `shell`, `shell/profile` |
| `.config/git`, `.config/nvim`, `.config/task`, `.config/npm` | same name |
| `.config/user-dirs.dirs`, `.config/user-dirs.conf` | `user-dirs/…` (single files) |
| `.config/wgetrc` | `wget/wgetrc` |
| `.justfile` | `just/justfile` |
| `.config/Code/User` | `vscode` (settings.json, mcp.json) |
| `.local/share/vscode/user-data/User/{settings,mcp}.json` | `vscode/…` (single files; the rest of that folder is VS Code state and stays local) |
| `.config/claude/skills/dotfiles` | `<repo>/.claude/skills/dotfiles` (this skill) |
| `.ssh` | `ssh` (public keys, config fragments, allowed_signers; private keys and inventory gitignored) |

## Commands (run in the repo)

- `just apply`: create or refresh the links, and clone oh-my-zsh/p10k if they're missing.
- `just check`: dry run with diff.
- `just system` / `just system-check`: the root playbook `system.yaml` (asks for the sudo password with `-K`). It holds system-level settings outside `$HOME`, tasks in `system/` (currently the suspend workarounds, see suspend.md). Without a TTY (Claude Code), run it as `pkexec ansible-playbook <repo>/system.yaml`.

## Syncing a change

1. Edit the live file; it is inside a linked folder, so the edit lands in the repo.
2. `git status -s`: stage what you meant to change with `git add <path>`.

**Tracking a new program:** `mv ~/.config/<prog> files/<prog>`, add `{ src: <prog>, dest: .config/<prog> }` to `dotfiles_links`, and run `just apply`. Add runtime files it writes (caches, backups, history) to `.gitignore`. Never commit secrets or personal data (keys, tokens, emails).

## Gitignored runtime files inside linked folders

Root `.gitignore` covers these:
- niri: `config.kdl.backup*`/`dmsbackup*` and the whole `dms/` folder. DMS generates it per machine (monitors, input), and `config.kdl` includes the four files with `include optional=true`, so niri starts before DMS has written them.
- nvim: `plugged/`, `autoload/`.
- shell: `oh-my-zsh/`, `powerlevel10k/`, `.zcompdump*`, history.
- git: `SSH_*_SETUP.md` (they contain personal emails).
- ssh: private keys (`up-linux-oliver`, `id_rsa`, `id_rsa.pub`), `config` (Ansible-managed), `inventory/`, `known_hosts*`, `authorized_keys`.

`files/udev/` holds udev rules. They are **copied** to `/etc/udev/rules.d` (not linked) by `tasks/install_udev_rules.yaml` with `become`, which then reloads and re-triggers udev for input devices.

`files/ssh/` is **linked** to `~/.ssh`. Public keys, per-machine config fragments (`config-bazzite`, `config-latitude`, …), `allowed_signers`, `config.bak/`, and `readme.md` are tracked. Private keys (`up-linux-oliver`, `id_rsa` symlinks), `config` (Ansible-managed, generated per machine), `inventory/`, `known_hosts*`, and `authorized_keys` are gitignored — they live in `files/ssh/` on disk (via the symlink) but are never committed. After a fresh `just apply`, copy those local-only files back from `.pre-dotfiles` or your backup.

Not tracked on purpose, because they differ per computer: DMS settings (`~/.config/dms`, with `DankMaterialShell` → `dms`), `~/.config/niri/dms/*.kdl`, `~/.ssh/config`, and VS Code's `pgsql.*` connection settings. Claude Code MCP env files (`~/.config/mcp-*/env`, see mcp.md) hold tokens and are never tracked. `vscode/mcp.json` takes secrets through `${input:…}` prompts, so never put literal tokens in it.

## Branches and commits

- `main` is the only working branch (new layout). `origin/feat-docker-image` is kept on purpose: it has unmerged work (Docker image build). Other branches were cleaned up 2026-12-06.
- Commit messages: conventional style, `type(scope): summary`, e.g. `feat(niri): …`, `fix(ssh): …`, `chore(ansible): …`. Scope = the program; use `dotfiles` for role changes.
- End every commit message with the org trailer: `Co-Authored-By: Bifrost <bifrost@upheads.no>`.
- Only commit or push when the user asks.
