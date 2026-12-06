# dotfiles

Personal Linux configuration managed with [Dotbot](https://github.com/anishathalye/dotbot).

## Requirements

- Bash and bash-completion
- Bash prompt colors are enabled when the terminal supports them (`tput setaf 1`)
- Git
- Python 3, used by Dotbot
- Optional tools configured here: Neovim, Vim, tmux, GnuPG, Docker, and Ansible

## Install

Clone the repository with submodules, then run the installer:

```bash
git clone --recurse-submodules <repository-url> ~/.dotfiles
~/.dotfiles/install
```

The installer initializes missing submodules and links the managed files into the
home directory. Existing destinations are force-replaced by Dotbot. Back up any
configuration that should be retained before running it on a new machine.
Start a new shell afterward, or run `source ~/.bashrc` in an existing Bash session.

For Termux, after checking out the repository, run:

```bash
bash bootstrap-termux.sh
```

The bootstrap selects the `packages-cf.termux.dev` mirror, upgrades Termux
packages, installs Git, Python, Starship, Vim, dnsutils, bash-completion, and
ncurses-utils, initializes both submodules, and runs the installer.
Python is installed without recommended packages because Dotbot does not need pip.
Other packages include their normal recommendations. Already installed packages
are not removed.

The main managed paths are:

- `~/.bashrc`, `~/.inputrc`, `~/.dircolors`, and `~/.config/starship.toml`
- `~/.gitconfig`
- `~/.config/nvim` and `~/.vimrc`
- `~/.tmux.conf`
- `~/.ssh/config`, `~/.ssh/config.d/90-linux.conf`
- `~/.local/bin`

SSH directories and repository sources are assigned restrictive permissions at
the end of installation. External submodules retain their upstream modes.

## Git Signing

The signing key is configured, but commits and tags are not signed automatically.
Sign explicitly on machines where the private key is available:

```bash
git commit -S
git tag -s <tag>
```

Per-repository automatic signing can be enabled with:

```bash
git config commit.gpgSign true
git config tag.gpgSign true
```

## Updates

Update the repository and pinned submodules normally:

```bash
git pull --ff-only
git submodule update --init --recursive
~/.dotfiles/install
```

Neovim plugins are managed by lazy.nvim and pinned in `nvim/lazy-lock.json`.
tmux plugins are managed by TPM; starting tmux bootstraps TPM when it is missing.

`do-updates.sh` runs the update-tagged tasks from the Ansible repository in
`~/infra` by default:

```bash
do-updates.sh [--limit HOSTS] [--tags TAGS] [--diff]
```

Override `INFRA_DIR`, `PLAYBOOK`, `TAGS`, `LIMIT`, or `DIFF` through the
environment when needed.


### SSH agent forwarding

The portable SSH config disables automatic forwarding. On a workstation
using Dotbot, add this to `~/.ssh/config.d/10-workstation.conf` to forward to
Syntax automatically:

```sshconfig
Host syntax syntax.tacomafia.net syntax.l.tacomafia.net 192.168.1.30
    ForwardAgent yes
```

For a one-off session, use `ssh -A -S none <host>`.
