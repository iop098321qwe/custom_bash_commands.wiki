# Updating

CBC update behavior is manual and command-driven.

## Check for updates

```bash
cbc update check
```

`cbc update check` calls the GitHub latest release API and compares the newest
tag to your local `CBC_VERSION`.

## Update scripts

```bash
cbc update
```

Optional verbose output:

```bash
cbc update -v
```

What `cbc update` does:

- Prompts for confirmation before overwriting local files.
- Performs a temporary sparse checkout of the GitHub repository.
- Copies updated scripts to:
  - `~/.custom_bash_commands.sh`
  - `~/.cbc_aliases.sh`
- Reloads CBC in the current shell.

## Related commands

- `changes` opens the changelog URL.
- `releases` opens the releases page URL.
- `readme` opens the README URL.
