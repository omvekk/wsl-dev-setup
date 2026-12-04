# WSL Dev Setup

Bootstrap a Debian 13 development environment on WSL 2. The installer requires
Debian 13 and a kernel that reports WSL 2. It refuses to run as root. Run it
as your normal user; it will ask for sudo when it needs root.

From a checkout:

```bash
./install.sh
```

`bash install.sh` does the same thing. If the script is started with `sudo`,
it switches back to the user who invoked sudo before installing anything.

From a fresh Debian, without cloning first:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/omvekk/wsl-dev-setup/main/install.sh)"
```

Set Git identity before the script starts. Without these variables the
identity is `your-name` and `you@example.com`.

```bash
GIT_NAME="your-name" GIT_EMAIL="you@example.com" ./install.sh
```

`RUN_DOCKER_HELLO_WORLD=1` also runs `docker run hello-world` during
installation. The Docker daemon and Compose plugin are checked either way.

## What it installs

Apt packages:

- build-essential
- bubblewrap
- ca-certificates
- curl
- git
- jq
- openssh-client
- pkg-config
- python3
- ripgrep
- systemd
- systemd-sysv
- unzip
- util-linux
- zsh
- zsh-autosuggestions
- zsh-syntax-highlighting

Other tools:

- Starship, installed to `~/.local/bin`, with the `pastel-powerline` preset
  written to `~/.config/starship.toml`
- fnm, Node.js LTS, and the npm that comes with that Node
- Corepack from the official npm package, enabled for that Node, and a warmed
  pnpm
- Playwright CLI (`@playwright/cli`) and Playwright-managed Chromium, including
  Chromium's Debian dependencies
- Docker Engine, the Docker CLI, containerd, Buildx, and the Compose plugin
  from Docker's Debian repository
- an ed25519 SSH key at `~/.ssh/id_ed25519` when that file is absent

When AppArmor is enabled and is restricting unprivileged user namespaces, the
installer also installs `apparmor-profiles` and `apparmor-utils`, copies
`bwrap-userns-restrict` into `/etc/apparmor.d`, and loads it. Otherwise that
step is skipped.

## Git

```bash
git config --global user.name "$GIT_NAME"
git config --global user.email "$GIT_EMAIL"
git config --global init.defaultBranch main
git config --global fetch.prune true
git config --global push.autoSetupRemote true
git config --global core.quotePath false
git config --global core.autocrlf input
git config --global branch.sort '-committerdate'
git config --global core.excludesFile '~/.config/git/ignore'
```

`fetch.prune` removes remote-tracking branches that are gone on the remote.
Local branches stay. `push.autoSetupRemote` sets the upstream on the first
push of a new branch. `core.quotePath=false` leaves non-ASCII paths readable.
`core.autocrlf=input` stores LF and converts CRLF on commit, without converting
files to CRLF on checkout. `branch.sort=-committerdate` lists recently
committed branches first.

`~/.config/git/ignore` ignores `.DS_Store`, `Thumbs.db`, `ehthumbs.db`,
`Desktop.ini`, `*~`, `*.swp`, and `*.swo`.

The public key is printed at the end of the install so it can be added to
GitHub. The private key has an empty passphrase.

## Shell

zsh becomes the login shell. `~/.zshenv` loads
`~/.local/lib/wsl-dev/node-env.sh` for interactive and non-interactive zsh,
including `zsh -c`, before `~/.zshrc`. `~/.bashrc` and `~/.profile` load the
same helper. The helper also sets `BASH_ENV` to itself, so a Bash process
started with that variable inherited initializes Node too. A Bash process
started on its own, without `BASH_ENV`, needs `bash -lc`. `zsh -f` skips the
user startup files.

The lines added to `~/.zshenv` and `~/.zshrc` sit between
`# >>> codex-wsl-dev-env >>>` and `# <<< codex-wsl-dev-env <<<`.
`~/.zshrc` enables completion, Starship, these aliases, and the two zsh
plugins:

```bash
alias gs="git status"
alias ga="git add"
alias gaa="git add --all"
alias gc="git commit"
alias gcm="git commit -m"
alias gp="git push"
alias gl="git pull"
alias gb="git branch"
alias gco="git checkout"
alias gcb="git checkout -b"
alias gd="git diff"
alias gds="git diff --staged"
alias logg="git log --oneline --graph --decorate --all"
alias ls="ls --color=auto"
alias l="ls -lah --color=auto"
alias la="ls -lAh --color=auto"
alias ll="ls -lh --color=auto"
alias lsa="ls -lah --color=auto"
```

## Node and pnpm

The installer puts the Node LTS on fnm and selects it as the fnm default.
Shell startup only selects a Node that is already installed. It looks for
`.node-version` and `.nvmrc` recursively and does not read `engines.node`.
zsh changes Node when you change directory. Bash selects Node when the shell
starts; after `cd` in an existing Bash, run `fnm use`. A missing declared
version stops that shell and does not download Node.

Startup exports:

```bash
export TMPDIR=/tmp
export COREPACK_HOME="$HOME/.cache/node/corepack"
export COREPACK_ENABLE_DOWNLOAD_PROMPT=0
export COREPACK_ENABLE_AUTO_PIN=0
export COREPACK_DEFAULT_TO_LATEST=0
export PLAYWRIGHT_MCP_BROWSER=chromium
```

`TMPDIR` and `COREPACK_HOME` are also set at the start of the installer, before
`~/.zshenv` exists. Windows-provided `TEMP`, `TMP`, and `LOCALAPPDATA` are left
unchanged. `COREPACK_HOME` keeps Corepack and downloaded pnpm versions on the
Linux filesystem.

For a Node version the machine does not have yet, from the project root:

```bash
fnm install
fnm use
npm install --global --engine-strict corepack@latest
corepack enable
pnpm install
```

Use a Corepack release that supports that Node. Each Node needs this Corepack
setup once. Projects still select their own pnpm through `packageManager`.

For a new project:

```bash
npm init -y
corepack use pnpm@latest
```

`corepack use` writes an exact pnpm version to `packageManager` and runs the
initial install. Commit `package.json` and `pnpm-lock.yaml`. Later installs on
another machine read `packageManager` and use that pnpm version.

```bash
pnpm install
pnpm add <package>
pnpm run dev
```

`corepack up` moves the project within the current pnpm major version.
`corepack use pnpm@latest` moves it to the latest release, including a new
major version.

## Playwright

The global CLI is installed with the fnm-managed npm. `playwright-cli` in
`~/.local/bin` keeps the Node path captured at installation, so a later project
Node does not change it. Chromium is installed with `playwright-cli
install-browser chromium --with-deps`. Browser binaries normally live under
`~/.cache/ms-playwright`. `PLAYWRIGHT_MCP_BROWSER=chromium` selects that
browser.

The installer launches this Chromium and checks a page title before it
finishes. A project's own Playwright version can require a different browser
build. Keep `@playwright/test` in the project rather than installing it
globally.

## Docker

The installer writes `systemd=true` under `[boot]` in `/etc/wsl.conf`. When
systemd is already PID 1, Docker is enabled and started. Otherwise Docker is
enabled for the next boot and started with `service`. The current user is
added to the `docker` group when that group exists.

Group membership and systemd take effect after a full WSL restart.

## After installation

Exit Debian and run this in PowerShell:

```powershell
wsl --shutdown
```

Start Debian again, then run these as your normal user:

```bash
ps -p 1 -o comm=
systemctl is-active docker
docker info
docker compose version
command -v node npm corepack pnpm playwright-cli
node --version
corepack --version
pnpm --version
playwright-cli --version
```

`ps` should print `systemd`, Docker should be `active`, and the other commands
should succeed. `docker info` without sudo confirms the group membership.

During installation the script already checks Starship, those tools in new
`zsh -c`, `zsh -lc`, `zsh -ic`, and `bash -c` shells, the Docker daemon and
Compose plugin, and a Chromium page load. A failure prints the stage name,
line, command, and exit code.
