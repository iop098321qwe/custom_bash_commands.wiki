# Wiki Command

The `wiki` command opens the Custom Bash Commands wiki or copies its URL.

## Usage

```bash
wiki [-h|-c|-C|-A|-F]
```

## Options

- `-h` show help.
- `-c` copy the wiki URL to the clipboard.
- `-C` open the Commands page.
- `-A` open the Aliases page.
- `-F` open the Functions page.

## Examples

```bash
wiki
wiki -c
wiki -A
```

## Notes

- Clipboard copy requires `xclip`.
- The Commands/Aliases/Functions pages link to consolidated references.
