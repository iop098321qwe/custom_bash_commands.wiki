# Cheatsheet

Quick reference for daily CBC usage.

## Core Commands

- `cbcs` list commands and aliases (`cbcs -a` for details).
- `display_info` show the current CBC version banner.
- `updatecbc` update CBC scripts and reload.
- `cbc pkg` manage optional CBC modules.
- `wiki` open the wiki (see [Wiki Command](Wiki-Command)).
- `wiki -C` open the Cheatsheet page.
- `wiki -A` open the Alias Reference.
- `wiki -F` open the Command Reference.

## Common Aliases

- `commands` or `commandsmore` show the command catalog with `bat`.
- `refresh` reload `~/.bashrc` and clear the screen.
- `line` open a file at a specific line in Neovim.
- `nv` fuzzy-select files into Neovim.
- `hsearch` / `hse` search shell history and copy to clipboard.

## Files and Media

- `ls`, `ll`, `la`, `lt` use `eza` for rich listings.
- `imv` launch the image viewer.
- `myip` show public IP address.

## Update Flow

- `changes` open the changelog.
- `releases` open GitHub releases.
- `updatecbc` update the scripts.

## Module Basics

- `cbc pkg install creator/repo` record a module.
- `cbc pkg load` install and source modules.
- `cbc pkg list` show installed modules and status.
- `cbc pkg update` update modules and reload.
