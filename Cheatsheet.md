# Cheatsheet

Quick reference for current CBC commands and aliases.

## Core commands

- `cbc list` list commands and aliases.
- `cbc list -v` list commands and aliases with descriptions.
- `display_version` (alias `dv`) print current version banner.
- `cbc doctor` run diagnostics.
- `cbc config edit` open config file in your editor.
- `cbc update check` check for a newer release.
- `cbc update` update local CBC scripts.
- `wiki` open the wiki.

## Module basics

- `cbc pkg install creator/repo` record a module source.
- `cbc pkg load` install missing modules and source entrypoints.
- `cbc pkg list` show module status.
- `cbc pkg update` update installed module repositories.
- `cbc pkg uninstall creator/repo` remove tracked module.

## Common aliases

- `refresh` reload `~/.bashrc` and clear terminal.
- `editbash` open `.bashrc` in `$EDITOR`.
- `fman` fuzzy-find and open manual pages.
- `ls`, `ll`, `la`, `lt` use `eza` for directory listings.
- `imv` open `imv-x11`.
- `myip` print public IP address.
- `ucbc` run `cbc update`.
