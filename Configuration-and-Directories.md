# Configuration and Directories

This page reflects current behavior in `custom_bash_commands.sh` and
`install_cbc.sh`.

## CBC config file

CBC reads configuration from `~/.config/cbc/cbc.config` when the file exists.

Supported keys:

- `CBC_SHOW_BANNER` (`true` or `false`)
- `CBC_BANNER_MODE` (`full` or `minimal`)
- `CBC_SOURCE_BASH_ALIASES` (`true` or `false`)
- `CBC_LIST_SHOW_DESCRIPTIONS` (`true` or `false`)

Use these commands to manage the file:

- `cbc config` (write defaults)
- `cbc config -f` (overwrite existing config)
- `cbc config edit [--reset]`
- `cbc config -e [--reset]`

## Shell startup behavior

When CBC is sourced in an interactive shell:

- It loads config values from `~/.config/cbc/cbc.config` when present.
- It auto-loads modules from `~/.config/cbc/modules`.
- It prints the version banner once per session when
  `CBC_SHOW_BANNER=true`.
- It sources `~/.cbc_aliases.sh` when the file exists.
- It warns when `~/.cbc_aliases.sh` is missing.
- It sources `~/.bash_aliases` when `CBC_SOURCE_BASH_ALIASES=true` and the
  file exists.

## Managed module paths

Defaults used by CBC:

- `CBC_CONFIG_DIR=~/.config/cbc`
- `CBC_CONFIG_FILE=~/.config/cbc/cbc.config`
- `CBC_MODULE_ROOT=~/.config/cbc/modules`
- `CBC_PACKAGE_MANIFEST=~/.config/cbc/packages.toml`
- `CBC_MODULE_ENTRYPOINT=cbc-module.sh`

You can override these with environment variables before sourcing CBC.

## Directories created by the installer

`install_cbc.sh` creates these directories:

- `~/Documents/Temporary/screenshots/`
- `~/Documents/Temporary/recordings/raw/`
- `~/Documents/Temporary/recordings/edited/`
- `~/Documents/github_repositories`
