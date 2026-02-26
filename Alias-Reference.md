# Alias Reference

This page reflects aliases currently defined in `cbc_aliases.sh`.

## Core CBC aliases

- `dv` -> `display_version`
- `ucbc` -> `cbc update`

## Shell and editor helpers

- `c` -> `clear`
- `editbash` -> `$EDITOR ~/.bashrc`
- `refresh` -> `source ~/.bashrc && clear`
- `s` -> `sudo`
- `v` -> `nvim`
- `vim` -> `nvim`
- `x` -> `chmod +x`
- `z` -> `zellij`

## Discovery and utility aliases

- `fman` -> `compgen -c | fzf | xargs man`
- `myip` -> `curl http://ipecho.net/plain; echo`
- `please` -> `sudo $(history -p !!)`
- `seebash` -> `bat ~/.bashrc`

## Media and language aliases

- `imv` -> `imv-x11`
- `py` -> `python3`
- `python` -> `python3`

## eza listing aliases

- `la` -> `eza --icons=always --group-directories-first -a`
- `lar` -> `eza --icons=always -r --group-directories-first -a`
- `le` -> `eza --icons=always --group-directories-first -s extension`
- `ll` -> `eza --icons=always --group-directories-first --smart-group --total-size -hl`
- `llt` -> `eza --icons=always --group-directories-first --smart-group --total-size -hlT`
- `lsd` -> `eza --icons=always --group-directories-first -D`
- `ls` -> `eza --icons=always --group-directories-first`
- `lsf` -> `eza --icons=always --group-directories-first -f`
- `lsr` -> `eza --icons=always --group-directories-first -r`
- `lt` -> `eza --icons=always --group-directories-first -T`

## Conditional alias

- `bat` -> `batcat` only when `/etc/os-release` has `ID_LIKE` containing
  `ubuntu`.
