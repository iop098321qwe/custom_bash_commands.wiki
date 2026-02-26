# Command Reference

Use `cbc list` and `cbc list -v` to view the current command and alias catalog
from your shell.

## cbc

Entry point for CBC subcommands.

```bash
cbc [subcommand]
```

Subcommands:

- `config`
- `doctor`
- `list`
- `pkg`
- `test`
- `update`
- `-h`

## cbc config

Create or edit CBC config.

```bash
cbc config [-f]
cbc config edit [--reset]
cbc config -e [--reset]
```

Options:

- `-h`, `--help` show help.
- `-f` overwrite existing config file.
- `-e` open config editor flow.

## cbc config edit

Open CBC config in editor.

```bash
cbc config edit [--reset]
cbc config -e [--reset]
```

Options:

- `-h`, `--help` show help.
- `--reset` rewrite defaults before opening editor.

Notes:

- Uses `$EDITOR` when valid.
- Falls back to `nvim`.

## cbc doctor

Run diagnostics for dependencies, files, modules, and network checks.

```bash
cbc doctor [-h]
```

## cbc list

List available CBC functions and aliases.

```bash
cbc list [options] [commands|aliases]
```

Options:

- `-h` show help.
- `-v` show descriptions.

Filters:

- `commands` (or `command`, `functions`, `function`)
- `aliases` (or `alias`)

## cbc pkg

Manage modules tracked in `~/.config/cbc/packages.toml`.

```bash
cbc pkg [subcommand]
```

Subcommands:

- `install <creator/repo|git-url|path>`
- `list` (default)
- `load`
- `uninstall <creator/repo|module-name>`
- `update`
- `-h`

## cbc test

Reload CBC scripts from a local repository.

```bash
cbc test [repo-path]
```

Notes:

- Default repo path is `~/Documents/github_repositories/custom_bash_commands`.

## cbc update

Update local CBC scripts and reload them.

```bash
cbc update [-v]
```

Options:

- `-h` show help.
- `-v` enable verbose update logging.

## cbc update check

Check GitHub for the latest release tag and compare against local version.

```bash
cbc update check
```

## changes

Open changelog URL, or copy it to clipboard.

```bash
changes [-h|-c]
```

## display_version

Print current CBC version banner.

```bash
display_version [-h]
```

Alias:

- `dv`

## dotfiles

Open dotfiles repository URL.

```bash
dotfiles [-h]
```

## readme

Open README URL, or copy it to clipboard.

```bash
readme [-h|-c]
```

## releases

Open releases URL, or copy it to clipboard.

```bash
releases [-h|-c]
```

## wiki

Open wiki URL, or jump to selected wiki pages.

```bash
wiki [-h|-c|-C|-A|-F]
```

Options:

- `-h` show help.
- `-c` copy wiki URL.
- `-C` open Cheatsheet page.
- `-A` open Alias Reference page.
- `-F` open Command Reference page.

Clipboard note:

- URL copy options use `wl-copy`.
