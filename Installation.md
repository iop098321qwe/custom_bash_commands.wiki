# Installation

CBC expects this exact repository path when using `install_cbc.sh`:

`~/Documents/github_repositories/custom_bash_commands`

If the repository is in a different location, the installer exits with an
error.

## 1) Install dependencies

Install the tools listed in [Dependencies](Dependencies) with your distro
package manager before running the installer.

## 2) Install with the provided script

```bash
mkdir -p ~/Documents/github_repositories
git clone https://github.com/iop098321qwe/custom_bash_commands \
  ~/Documents/github_repositories/custom_bash_commands
cd ~/Documents/github_repositories/custom_bash_commands
./install_cbc.sh
```

The installer does the following:

- Verifies the current path is the expected repository location.
- Copies `custom_bash_commands.sh` to `~/.custom_bash_commands.sh`.
- Copies `cbc_aliases.sh` to `~/.cbc_aliases.sh`.
- Marks both copied files executable.
- Appends `source ~/.custom_bash_commands.sh` to `~/.bashrc` when missing.
- Creates these directories:
  - `~/Documents/Temporary/screenshots/`
  - `~/Documents/Temporary/recordings/raw/`
  - `~/Documents/Temporary/recordings/edited/`
  - `~/Documents/github_repositories`
- Waits five seconds, then sources `~/.bashrc`.

## 3) Manual install (optional)

```bash
cp custom_bash_commands.sh ~/.custom_bash_commands.sh
cp cbc_aliases.sh ~/.cbc_aliases.sh
chmod +x ~/.custom_bash_commands.sh ~/.cbc_aliases.sh
```

Add this line to `~/.bashrc` if it is not already present:

```bash
source ~/.custom_bash_commands.sh
```

Open a new shell or run `refresh` to load CBC.
