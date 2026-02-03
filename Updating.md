# Updating

CBC supports two update paths: an automatic release check on shell startup and
the manual `updatecbc` command.

## Automatic Release Check

On shell startup, CBC checks GitHub releases and caches the latest version in:

- `~/.cache/custom_bash_commands/update_check`

You can tune the timing with:

- `CBC_UPDATE_CHECK_INTERVAL` (seconds; default 43200)
- `CBC_UPDATE_NOTIFY_INTERVAL` (seconds; default 21600)

When a newer version is found, CBC prints a banner with the update command and
the release URL.

## Manual Update

```bash
updatecbc
```

`updatecbc` performs a sparse checkout of the repository and overwrites:

- `~/.custom_bash_commands.sh`
- `~/.cbc_aliases.sh`

After copying, it reloads CBC and prints the version info. A confirmation
prompt is shown before the overwrite (gum when available).

## Changelog and Releases

- `changes` opens the changelog in a browser.
- `releases` opens the GitHub releases page.
