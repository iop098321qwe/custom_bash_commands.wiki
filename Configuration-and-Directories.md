# Configuration and Directories

CBC configures itself at shell startup and manages a small set of directories
and cache files. The behavior below reflects the current scripts.

## Shell Integration

- `install_cbc.sh` appends `source ~/.custom_bash_commands.sh` to `~/.bashrc`.
- `custom_bash_commands.sh` also checks and appends the same sourcing line if
  missing.
- If `~/.bash_aliases` exists, it is sourced after CBC to preserve user aliases.
- `custom_bash_commands.sh` sources `~/.cbc_aliases.sh` to load the alias catalog.
- `display_info` runs once per interactive shell session, gated by the
  `CBC_INFO_SHOWN` environment variable.

## Directories Created

`setup_directories` runs during shell startup and creates the following
directories if they do not exist:

- `~/Documents/Temporary/screenshots/`
- `~/Documents/Temporary/recordings/raw/`
- `~/Documents/Temporary/recordings/edited/`
- `~/Documents/github_repositories/`

Note: the help text for `setup_directories` references “Grymm's Grimoires,” but
the current implementation does not create that directory.

## CBC Module Paths

CBC modules are stored under `~/.config/cbc` by default:

- `CBC_CONFIG_DIR` (default: `~/.config/cbc`)
- `CBC_MODULE_ROOT` (default: `~/.config/cbc/modules`)
- `CBC_PACKAGE_MANIFEST` (default: `~/.config/cbc/packages.toml`)
- `CBC_MODULE_ENTRYPOINT` (default: `cbc-module.sh`)

You can override these variables in your shell environment before sourcing CBC.

## Update Check Cache

The release check caches metadata in:

- `~/.cache/custom_bash_commands/update_check`

You can control polling behavior with:

- `CBC_UPDATE_CHECK_INTERVAL` (seconds; default 43200)
- `CBC_UPDATE_NOTIFY_INTERVAL` (seconds; default 21600)
