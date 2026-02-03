# Troubleshooting

## Installer path error

`install_cbc.sh` requires the repository to be located at:

- `~/Documents/github_repositories/custom_bash_commands`

If the path is different, move the repository and rerun the installer.

## Commands not found after install

- Confirm `source ~/.custom_bash_commands.sh` is in `~/.bashrc`.
- Run `refresh` or open a new shell session.

## Clipboard features fail

`wiki -c`, `changes -c`, and history search aliases require `xclip`. Install it
or remove the `-c` option.

## `updatecbc` fails

`updatecbc` requires `git` and a network connection. Ensure both are available
and retry.

## `commands` output is empty or errors

`commands` and `commandsmore` rely on `bat`/`batcat` and `cbcs`. Confirm `bat`
is installed (or `batcat` on Ubuntu) and that CBC is sourced.

## `i` alias uses apt on Arch

The `i` alias expands to `sudo apt install`, which is not available on Arch.
Override it in your `~/.bashrc` if you want an Arch-friendly install shortcut:

```bash
alias i='sudo pacman -S'
```

## `ext` or `fh` not available

The `ext` and `fh` aliases map to `extract` and `filehash`. If those functions
are not available in your environment, the aliases will fail.
