# Installation

CBC targets Arch Linux and expects Bash as the interactive
shell. The installer assumes the repository lives in
`~/Documents/github_repositories/custom_bash_commands`.

## Install dependencies (Arch)

Use `pacman` to install the baseline tools:

```bash
sudo pacman -S --needed \
  bash git curl python sed gawk coreutils findutils \
  xdg-utils fzf bat eza neovim xclip
```

Notes:

- Install `bat` for the `commands` and `commandsmore` aliases.
- Install `gum` for styled prompts (CBC falls back when gum is missing).
- Some aliases use `sudo`; ensure `sudo` is installed and configured.

## Install via the provided script

```bash
mkdir -p ~/Documents/github_repositories
git clone https://github.com/iop098321qwe/custom_bash_commands \
  ~/Documents/github_repositories/custom_bash_commands
cd ~/Documents/github_repositories/custom_bash_commands
./install_cbc.sh
```

The installer:

- Verifies the repository path.
- Copies `custom_bash_commands.sh` to `~/.custom_bash_commands.sh`.
- Copies `cbc_aliases.sh` to `~/.cbc_aliases.sh`.
- Appends `source ~/.custom_bash_commands.sh` to `~/.bashrc` if missing.

Open a new shell or run `refresh` to load CBC.

## Manual install

If you prefer not to run the installer:

```bash
cp custom_bash_commands.sh ~/.custom_bash_commands.sh
cp cbc_aliases.sh ~/.cbc_aliases.sh
chmod +x ~/.custom_bash_commands.sh ~/.cbc_aliases.sh
```

Add this to the end of `~/.bashrc` if it is not already present:

```bash
source ~/.custom_bash_commands.sh
```
