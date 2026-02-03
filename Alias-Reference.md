# Alias Reference

This page documents the aliases loaded from `~/.cbc_aliases.sh`. Some aliases
depend on external tools (see [Dependencies](Dependencies)).

| Alias | Expands To | Notes |
| --- | --- | --- |
| `bat` | `batcat` | Only set on Ubuntu-based systems. |
| `c` | `clear` | Clear the terminal. |
| `comm` | `commands` | Shortcut for `commands`. |
| `commm` | `commandsmore` | Shortcut for `commandsmore`. |
| `commands` | `cbcs \| bat` | Lists commands via `bat`/`batcat`. |
| `commandsmore` | `cbcs -a \| bat` | Commands with descriptions. |
| `di` | `display_info` | Show version info. |
| `dv` | `display_version` | Show version banner. |
| `editbash` | `$EDITOR ~/.bashrc` | Edit `.bashrc` with your editor. |
| `ext` | `extract` | Requires an `extract` function or binary. |
| `fh` | `filehash` | Requires a `filehash` function or binary. |
| `fman` | `compgen -c \| fzf \| xargs man` | Fuzzy-find man pages. |
| `fzf` | `fzf -m` | Enable multi-select by default. |
| `hsearch` | `historysearch` | Fuzzy search shell history. |
| `hse` | `historysearchexact` | History search with exact matching. |
| `hs` | `historysearch` | Fuzzy search shell history. |
| `historysearch` | long pipeline | Copies chosen history to clipboard. |
| `historysearchexact` | long pipeline | Exact match history copy. |
| `i` | `sudo apt install` | Install packages. |
| `imv` | `imv-x11` | Image viewer (X11). |
| `la` | `eza ... -a` | Show all files with icons. |
| `lar` | `eza ... -r -a` | Reverse sort with icons. |
| `le` | `eza ... -s extension` | Sort by extension. |
| `line` | `read + fzf + nvim` | Open file at line number. |
| `ll` | `eza ... -hl` | Long listing with totals. |
| `llt` | `eza ... -hlT` | Tree view with totals. |
| `ls` | `eza ...` | Replace `ls` with `eza`. |
| `lsd` | `eza ... -D` | Directories only. |
| `lsf` | `eza ... -f` | Unsorted. |
| `lsr` | `eza ... -r` | Reverse order. |
| `lt` | `eza ... -T` | Tree view. |
| `myip` | `curl http://ipecho.net/plain; echo` | Show public IP. |
| `nv` | `fzf ... \| nvim` | Multi-select into Neovim. |
| `please` | `sudo $(history -p !!)` | Re-run last command with sudo. |
| `py` | `python3` | Python alias. |
| `python` | `python3` | Python alias. |
| `refresh` | `source ~/.bashrc && clear` | Reload shell config. |
| `rh` | `regex_help` | Regex cheat-sheets. |
| `s` | `sudo` | Sudo shorthand. |
| `seebash` | `bat ~/.bashrc` | View `.bashrc` with syntax highlighting. |
| `test` | `source repo scripts` | Load repo scripts for testing. |
| `ucbc` | `updatecbc` | Update CBC. |
| `v` | `nvim` | Neovim alias. |
| `vim` | `nvim` | Neovim alias. |
| `x` | `chmod +x` | Make executable. |
| `z` | `zellij` | Zellij shorthand. |

Notes:

- `historysearch` and `historysearchexact` use `xclip` for clipboard support.
- `commands` and `commandsmore` rely on `bat`/`batcat` and `cbcs`.
- Aliases that reference `extract` or `filehash` require those functions or
  commands to be available in your environment.
