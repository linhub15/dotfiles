# Omarchy setup

- Fixed monitor scaling, workspace placement, and the boot/login screen.
- Installed Wiremix for terminal sound management.
- Use Strata as the file manager instead of Nautilus (Nautilus and nautilus-python removed).
- Switched from Bash to zsh with the dotfiles Starship prompt and Omarchy conveniences: eza, zoxide, fzf, bat previews, aliases, history, completion, and automatic directory listings.

## Zsh settings

`.zshrc` and `.zshenv` save the current Omarchy shell settings, including these
command-line navigation shortcuts:

| Shortcut | Action |
| --- | --- |
| Ctrl+Left | Move backward one word |
| Ctrl+Right | Move forward one word |
| Home | Move to the start of the command line |
| End | Move to the end of the command line |

To restore the settings:

```sh
cp ~/src/dotfiles/omarchy/.zshrc ~/.zshrc
cp ~/src/dotfiles/omarchy/.zshenv ~/.zshenv
exec zsh
```

## Default terminal: Ghostty

Ghostty is the default terminal on Omarchy, matching the terminal used on macOS.
`ghostty/config` saves the current settings; `xdg-terminals.list` selects
`com.mitchellh.ghostty.desktop` for Omarchy terminal launches, including Super+Enter.

Install Ghostty, then restore the configuration from this checkout:

```sh
omarchy install terminal ghostty
mkdir -p ~/.config/ghostty
cp ~/src/dotfiles/omarchy/ghostty/config ~/.config/ghostty/config
cp ~/src/dotfiles/omarchy/xdg-terminals.list ~/.config/xdg-terminals.list
omarchy restart terminal
```

The configuration uses Zsh, JetBrainsMono Nerd Font at size 11, 14-pixel padding,
and Omarchy's current theme colors. Existing Foot sessions can be closed when
finished; new default-terminal launches use Ghostty.

Keep `bindkey -e` in `.zshrc` to select Emacs bindings. Ctrl+L clears the
screen, and Ctrl+W deletes the previous word.

| Shortcut | Action |
| --- | --- |
| Ctrl+Backspace | Send Ctrl+W to delete the previous word |
| Ctrl+Shift+C / Ctrl+Insert | Copy to clipboard |
| Ctrl+Shift+V / Shift+Insert | Paste from clipboard |
| Shift+Enter | Send CSI-u `13;2u` for terminal applications |
| Alt+Shift+Enter | Send CSI-u `13;4u` for tmux's horizontal split |
| Ctrl+Alt+Arrow | Pass through to tmux pane navigation |
| Alt+1–9 | Pass through to tmux window selection |
| Ctrl+click | Open a URL in the default browser |

Ghostty's conflicting pane-navigation and tab-selection bindings are disabled so
these tmux shortcuts reach tmux. Ctrl+Shift+Plus, Ctrl+Shift+Minus, and
Ctrl+Shift+0 retain the font-size controls previously used in Foot.

SSH compatibility is enabled with `shell-integration-features = no-cursor,ssh-env`.
Ghostty's shell integration uses `xterm-256color` for SSH connections, avoiding
missing `xterm-ghostty` terminfo on older servers. This does not automatically
install terminfo on servers.

## Monitor scaling

Keep AOC 2590G4 (DP-2) at 1x and MSI MAG 275UD E14 (DP-1) at 2x.
AOC is on the left at `0x0`; MSI is on the right at `1920x0`. Both currently use 60 Hz.
Keep workspace 1 on AOC (DP-2) and workspace 2 on MSI (DP-1), persistent across logins.
Set explicit per-monitor rules in `~/.config/hypr/monitors.lua`.

Disable the default monitor scaling hotkeys in `~/.config/hypr/bindings.lua`
to avoid accidental changes. Super+/ scales up and Super+Alt+/ scales down;
the scaling command can also rewrite the generic default scale.

```lua
hl.unbind("SUPER + SLASH")
hl.unbind("SUPER + ALT + SLASH")
```

## Default agent shortcut

Use **Super+Shift+A** (Omarchy's former ChatGPT web app shortcut) to launch the
default agent. Remove the original **Super+Ctrl+Shift+A** agent shortcut.
Add these overrides to `~/.config/hypr/bindings.lua`:

```lua
hl.unbind("SUPER + SHIFT + A")
hl.unbind("SUPER + SHIFT + CTRL + A")
o.bind("SUPER + SHIFT + A", "Agent", "omarchy-agent --pick")
```

## File manager

Use Strata for folders and “Open file location” requests.
**Super+Shift+F** opens Strata; **Super+Alt+Shift+F** opens the terminal's current folder.

Install and set the default folder handler:

```sh
omarchy pkg add strata
xdg-mime default io.github.lgse.Strata.desktop inode/directory
install -Dm644 /usr/share/strata/io.github.lgse.Strata.FileManager1.service \
  ~/.local/share/dbus-1/services/io.github.lgse.Strata.FileManager1.service
```

Add these overrides to `~/.config/hypr/bindings.lua`:

```lua
hl.unbind("SUPER + SHIFT + F")
hl.unbind("SUPER + ALT + SHIFT + F")
o.bind("SUPER + SHIFT + F", "File manager", { launch = "strata" })
o.bind("SUPER + ALT + SHIFT + F", "File manager (cwd)",
  "uwsm-app -- strata \"$(omarchy-cmd-terminal-cwd)\"")
```

Apply with `hyprctl reload` and check `hyprctl configerrors`.

## MEGA integration for Strata

The custom MEGAcmd provider source, icons, installer and tests live in
[`strata/providers/mega`](strata/providers/mega/README.md). It displays sync status
on configured sync-root folders, including `~/notes` synced with MEGA `/notes`,
and indexed cloud-metadata comparison badges on their files and subfolders.
Linux filesystem watches mark changed paths and ancestor folders dirty. Metadata
is cached for 24 hours, with targeted refreshes and a six-hour audit. The first
startup indexes the notes tree; normal browsing reuses saved statuses.
The private SQLite cache is `~/.cache/strata-mega/metadata.sqlite3` and stays
outside this repository.

Install or update the provider from this checkout:

```sh
python3 ~/src/dotfiles/omarchy/strata/providers/mega/install.py
```

Then fully quit and reopen Strata. Newer builds also provide
**Settings → Integrations → Refresh**; the October 13 Omarchy build has no such
settings page but does load providers at startup. The installer
generates `provider.json` with this machine's paths and copies runtime files into
`~/.config/strata/providers/mega/`. Credentials and MEGAcmd session data are not
part of this repository. MEGAcmd must be installed and running separately.
