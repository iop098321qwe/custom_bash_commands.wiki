# Troubleshooting

## Installer path error

`install_cbc.sh` requires the repository at:

- `~/Documents/github_repositories/custom_bash_commands`

Move the repository to that path and rerun the installer.

## CBC commands not found after install

- Confirm `source ~/.custom_bash_commands.sh` exists in `~/.bashrc`.
- Run `refresh` or open a new shell.
- Check that `~/.custom_bash_commands.sh` exists.

## Alias file warning at startup

CBC warns when `~/.cbc_aliases.sh` is missing. Re-run `install_cbc.sh` or copy
`cbc_aliases.sh` to `~/.cbc_aliases.sh` manually.

## Clipboard copy options fail

`wiki -c`, `changes -c`, `readme -c`, and `releases -c` use `wl-copy`.
Install `wl-copy` and retry.

## `cbc list` formatting looks plain

`cbc list` uses `bat` first, then `batcat`. If neither is installed, CBC prints
plain output.

## `cbc update` or `cbc pkg` fails

- Ensure `git` is installed.
- Ensure network access to GitHub.
- Use `cbc doctor` to check dependencies and network status.
