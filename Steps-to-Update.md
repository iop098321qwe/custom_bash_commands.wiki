# Steps to Update

Follow these steps when making changes to CBC scripts or documentation.

## 1. Plan the change

- Identify the user-facing behavior to update.
- Locate the owning file in `custom_bash_commands.sh` or `cbc_aliases.sh`.
- Confirm dependencies in `docs/dependencies.md`.

## 2. Implement

- Add or modify functions in `custom_bash_commands.sh`.
- Add or modify aliases in `cbc_aliases.sh`.
- Follow the in-script section structure and `-h` usage pattern.

## 3. Keep `cbc list` accurate

Update the following arrays in `custom_bash_commands.sh`:

- `function_names`
- `function_descs`
- `alias_names`
- `alias_descs`

`cbc list` is the discovery source of truth. Do not leave it stale.

## 4. Update documentation

- `README.md` for user-facing behavior changes.
- `docs/standard_operating_procedures.md` for process changes.
- `docs/dependencies.md` if new tools are required.
- This wiki for changes to commands or workflows.

## 5. Manual test

- Source CBC or open a fresh shell session.
- Run each updated function with `-h` to validate help text.
- Run `cbc list` and `cbc list -v` to ensure listings are current.
- Run `cbc doctor` to validate dependencies and key files.
- Verify any external tools required by the change are installed.
