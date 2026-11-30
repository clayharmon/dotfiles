# dotfiles

Managed with [chezmoi](https://www.chezmoi.io). Three groups, set in `.chezmoiignore`:

- **shared:** fish, kitty, mise, neovim, the Claude Code status line
- **macOS:** herdr, starship, atuin, AeroSpace, sketchybar, borders, Karabiner,
  Hammerspoon, git identity, the setup scripts
- **Linux (Arch + Hyprland):** hypr, waybar, mako, fuzzel, tmux, gdb, podman,
  ncspot, a few fish functions

Shared files handle the OS difference in one of three ways: a runtime check
(`uname` in fish), kitty's `include ${KITTY_OS}.conf`, or a chezmoi template
(`mise/config.toml.tmpl`, `fish_plugins.tmpl`). `~/.claude/settings.json` is
not tracked; `dot_claude/modify_settings.json` sets only its `statusLine` key.

## first time setup

### macOS

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install chezmoi
chezmoi init --apply clayharmon
```

### arch linux

```
sudo pacman -S chezmoi git
chezmoi init --apply clayharmon
```

On Linux this only writes the config files. No scripts run, and packages are
installed by hand. Turn on the nightly backup with
`systemctl --user enable --now backup.timer` once `~/.config/backup/env` exists.

`chezmoi init --apply` writes the dotfiles. On macOS it then runs the scripts
below in order. Scripts 02 to 05 need `sudo` at some point, so run it in a
terminal you are watching.

## what the scripts do (macOS)

1. `01-bootstrap`: Homebrew (macOS), mise, node/python/ruby, rustup
2. `02-packages`: everything in `~/.config/homebrew/Brewfile` through `brew bundle`, then Claude Code
3. `03-shell-setup`: fish as login shell, fisher plugins, herdr completions and plugins
4. `04-macos-defaults`: Dock, Finder, keyboard, hidden menu bar, starts the sketchybar, borders and herdr services
5. `05-backup-agent`: loads the nightly backup LaunchAgent once `~/.config/backup/env` exists
6. `06-firefox`: Firefox Developer Edition policies and `user.js`. It fails, and reruns on the next `chezmoi apply`, in two cases:
   - Firefox has no profile yet. Open Firefox Developer Edition once and quit it.
   - macOS blocks the terminal from reading `~/Library/Application Support/Firefox`. Allow the terminal in System Settings > Privacy & Security > Full Disk Access and restart it.

Scripts 01 and 02 run before any file is written. Scripts 03 to 06 run after,
because they read files this repo writes: 03 needs `fish_plugins`, and 04 starts
sketchybar and herdr, which need their configs. Firefox is last, so its
failure blocks nothing else.

Scripts 01, 03, 04 and 06 are `run_once_`: chezmoi runs each one the first time it
sees that exact content. Scripts 02 and 05 are `run_onchange_`: 02 reruns when the
Brewfile changes and 05 when the plist changes. On a machine that is already set
up, skip them all with `chezmoi apply --exclude=scripts`.

## packages

`~/.config/homebrew/Brewfile` is the list of every Homebrew formula and app
this machine should have. `HOMEBREW_BUNDLE_FILE` points at it, so these work
from any directory:

```
brew bundle                    # install what is listed
brew bundle cleanup            # print what is installed but not listed
brew bundle cleanup --force    # remove it
```

To keep a new tool, add a line to `dot_config/homebrew/Brewfile.tmpl`. Project
tools belong in that project's `mise.toml`, not here.

## layout

```
~/code        git repos
~/money       ledger, taxes, statements
~/run         GPX and FIT files, training plans
~/docs        documents and books
~/Downloads   inbox
```

chezmoi creates the first four with mode 700, so only you can read them. The
home folder itself is not managed: run `chmod 700 ~` once.

## backup

`backup` snapshots the folders in `~/.config/backup/paths` to a restic
repository, skips the names in `~/.config/backup/excludes`, then prunes to 30
daily, 26 weekly and 24 monthly snapshots. It runs at 04:00 from a LaunchAgent
on macOS and a systemd user timer on Linux.

```
backup              # snapshot now
backup dry          # show what a snapshot would add
backup snapshots    # any other word is passed to restic
```

`~/.config/backup/env` holds the repository address and keys, and
`~/.config/backup/password` holds the repository password. Neither is in this
repo. Copy both to a new machine by hand. Without the password the repository
cannot be read.

## daily workflow

```
chezmoi add ~/.config/something      # track a new file
chezmoi re-add                       # re-import all changed files (skips templates)
chezmoi diff                         # see what would change
chezmoi apply                        # apply changes from repo to ~
chezmoi update                       # pull remote + apply
chezmoi cd                           # cd into the repo
```

## push changes

```
chezmoi cd
git add -A && git commit -m "update" && git push
```

## secrets

API keys are not in this repo and never in `fish_variables`. `secrets edit` stores
them age-encrypted in `~/.config/fish/secrets.env.age`; `secrets` exports them
into the current shell. The age key lives in `~/.config/sops/age/shell.txt` and is
copied to a new machine by hand.

## work machines

`chezmoi init` asks once whether this is a work machine and writes `work = true`
into `~/.config/chezmoi/chezmoi.toml`. That flag switches: work git identity, the
PR Monitor sketchybar item, no herdr plugins, and the short Brewfile (29 formulae
and 7 casks, with no personal apps or tools). A work machine also gets no
`~/code`, `~/money`, `~/run` or `~/docs` folders, no backup job and no `06-firefox`
script, so `chezmoi apply` never needs sudo there.

It also asks for `github_org`. The herdr `clay` bar counts your PRs merged in that
org since Monday; leave it blank to count every org.

This repo is public, so nothing employer-specific is in it. These local files are
never committed; copy them to a new work machine by hand:

- `~/.config/git/local` sets the work `user.email`. `~/.gitconfig` includes it last,
  so it wins over the template's identity.
- `~/.claude/CLAUDE.work.md`, which `CLAUDE.md` imports.
- The herdr-app `board` and `dx-ranks` mods. The `clay` layout shows their panels on
  work machines.

## not in this repo

`~/.claude/settings.json`. Claude Code rewrites it (plugins, accepted prompts,
effort) and it differs per machine, so it is set up by hand once per machine.

## neovim language servers

The nvim config enables a language server only when its binary is on PATH, so
a machine without them still opens files fine. To get Ruby, Python and
TypeScript/JavaScript (C, Go and Rust come with their toolchains):

On macOS, neovim and tree-sitter-cli come from the Brewfile and uv from mise.
On Arch, install all three with pacman (nvim 0.12+).

```
uv tool install basedpyright
uv tool install ruff
npm i -g --prefix ~/.local typescript@6 typescript-language-server vscode-langservers-extracted
```

- ruby-lsp: the mise `postinstall` hook installs it for each new Ruby. For a
  Ruby that's already installed: `gem install ruby-lsp --no-document`.
- `typescript@6`, not latest: TypeScript 7 (the Go rewrite) has no tsserver,
  and ts_ls needs one for files outside a project. Projects use their own.
- Everything lands in `~/.local/bin`, which the fish config puts on PATH.
- Formatting is F3. Prettier runs only when the project has its own config
  and `node_modules`; otherwise the language server formats.
