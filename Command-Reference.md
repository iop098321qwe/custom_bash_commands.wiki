# Command Reference

This page documents the functions exposed by CBC. Use `cbcs` to verify the
current command list in your shell and `cbcs -a` for descriptions.

## arch_dotfiles

Open the Arch Linux dotfiles repository in your default browser.

```bash
arch_dotfiles [-h]
```

Options:

- `-h` shows help.

## cbc

Entry point for CBC subcommands.

```bash
cbc [subcommand]
```

Subcommands:

- `pkg` manage CBC modules (see below).
- `-h` show help.

## cbc pkg

Manage CBC modules defined in `packages.toml`.

```bash
cbc pkg [subcommand]
```

Subcommands:

- `install <creator/repo|git-url|path>` record a module in the manifest.
- `list` show manifest entries and update status (default).
- `load` clone/install modules and source each entrypoint.
- `uninstall <creator/repo|module-name>` remove a module from manifest and disk.
- `update` fast-forward installed module repositories and refresh metadata.
- `-h` show help.

Examples:

```bash
cbc pkg
cbc pkg install creator/example-module
cbc pkg load
cbc pkg update
```

## cbcs

List CBC functions and aliases. Use `-a` for descriptions.

```bash
cbcs [-h|-a]
```

Options:

- `-a` show descriptions.
- `-h` show help.

## changes

Open the CBC changelog in a browser or copy its URL.

```bash
changes [-h|-c]
```

Options:

- `-c` copy the changelog URL to the clipboard.
- `-h` show help.

## display_info

Show CBC version information. Runs automatically once per interactive session.

```bash
display_info [-h]
```

Options:

- `-h` show help.

## display_version

Print the current CBC version banner with quick links.

```bash
display_version [-h]
```

Options:

- `-h` show help.

## dotfiles

Open the dotfiles repository in your default browser.

```bash
dotfiles [-h]
```

Options:

- `-h` show help.

## regex_help

Display regex cheat-sheets for popular flavors.

```bash
regex_help [-f <flavor>] [-i] [-l] [-h]
```

Options:

- `-f <flavor>` show a specific flavor (default: PCRE).
- `-i` choose a flavor interactively (gum, fzf, or select).
- `-l` list available flavors and typical tools.
- `-h` show help.

## releases

Open the CBC releases page in a browser or copy its URL.

```bash
releases [-h|-c]
```

Options:

- `-c` copy the releases URL to the clipboard.
- `-h` show help.

## setup_directories

Create commonly used directories under `~/Documents`.

```bash
setup_directories [-h]
```

Options:

- `-h` show help.

## updatecbc

Update CBC scripts via sparse checkout and reload the shell configuration.

```bash
updatecbc [-h]
```

Options:

- `-h` show help.

Notes:

- Prompts for confirmation (gum when available) before overwriting
  `~/.custom_bash_commands.sh` and `~/.cbc_aliases.sh`.
- Requires `git` and a network connection.

## wiki

Open the CBC wiki in your default browser or copy its URL.

See [Wiki Command](Wiki-Command) for full usage and examples.

```bash
wiki [-h|-c|-C|-A|-F]
```

Options:

- `-c` copy the wiki URL to the clipboard.
- `-C` open the Cheatsheet page.
- `-A` open the Alias Reference page.
- `-F` open the Command Reference page.
- `-h` show help.

Notes:

- Clipboard copy requires `xclip`.
