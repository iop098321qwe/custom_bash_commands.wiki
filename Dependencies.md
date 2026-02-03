# Dependencies

CBC targets Arch Linux. Install these tools for the full feature set.

## Required (baseline)

Arch package names:

- bash
- git
- curl
- python
- sed
- gawk
- coreutils (for `sha256sum`, `sort`, `xargs`)
- findutils (for `find`)
- xdg-utils (for `xdg-open`)
- gum (UI styling; CBC falls back when missing)
- fzf
- bat
- eza
- neovim

## Recommended for full functionality

These are used by specific commands or aliases:

- xclip (clipboard integration for history search and URL copy)
- imv (image viewer for `imv` alias)
- zellij (terminal multiplexer for `z` alias)
- sudo (used by `s`, `i`, and `please` aliases)
- yt-dlp (media utilities referenced in the main script)
