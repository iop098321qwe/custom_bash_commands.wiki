# Wiki Command

The `wiki` command opens the Custom Bash Commands wiki or copies its URL.

## Usage

```bash
wiki [-h|-c|-C|-A|-F]
```

## Options

- `-h` show help.
- `-c` copy the wiki URL to the clipboard.
- `-C` open the Cheatsheet page.
- `-A` open the Alias Reference page.
- `-F` open the Command Reference page.

## Examples

```bash
wiki
wiki -c
wiki -A
wiki -F
```

## Notes

- Clipboard copy requires `wl-copy`.
