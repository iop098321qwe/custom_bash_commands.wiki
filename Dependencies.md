# Dependencies

CBC targets Arch Linux. Install these tools for the full
feature set.

## Required (baseline)

- bash
- git
- curl
- python
- sed
- gawk
- coreutils (for `sha256sum`, `sort`, `xargs`)
- findutils (for `find`)
- xdg-utils (for `xdg-open`)
- fzf
- bat
- eza
- neovim

## Recommended for full functionality

These are used by specific commands or aliases:

- gum (UI styling; CBC falls back when missing)
- xclip (clipboard integration for history search and URL copy)
- imv (image viewer for `imv` alias)
- zellij (terminal multiplexer for `z` alias)
- sudo (used by `s` and `please` aliases)
- yt-dlp (media utilities referenced in the main script)
