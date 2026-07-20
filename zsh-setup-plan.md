# Zsh + Oh My Zsh Setup Plan (Ubuntu)

Reproducible install for the `.zshrc` in this workspace. Run each section in order; each assumes the previous succeeded.

## Plugins detected in `.zshrc`

From `plugins=(git zsh-syntax-highlighting zsh-autosuggestions history-substring-search fzf)`:

| Plugin                     | Source                           | Install needed? |
| -------------------------- | -------------------------------- | --------------- |
| `git`                      | Built into oh-my-zsh             | No              |
| `zsh-syntax-highlighting`  | External (zsh-users)             | Yes — git clone |
| `zsh-autosuggestions`      | External (zsh-users)             | Yes — git clone |
| `history-substring-search` | Built into oh-my-zsh             | No              |
| `fzf`                      | External CLI + oh-my-zsh wrapper | Yes — apt/git   |

The `.zshrc` also assumes **nvm** and **pyenv** are present — those must be installed or their `eval`/`source` lines will no-op or error.

---

## 1. Install zsh + prerequisites

```bash
sudo apt update
sudo apt install -y zsh git curl wget build-essential
zsh --version   # sanity check
```

## 2. Install oh-my-zsh

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended
```

`--unattended` stops the installer from launching zsh and overwriting `.zshrc`. Any existing one is backed up to `~/.zshrc.pre-oh-my-zsh`.

## 3. Install the external plugins

```bash
# zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting

# zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-autosuggestions.git \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```

`history-substring-search` and `git` are already in `~/.oh-my-zsh/plugins/` — nothing to clone.

For `fzf` pick one:

- **apt version (simpler)** — the oh-my-zsh `fzf` plugin auto-detects it:
  ```bash
  sudo apt install -y fzf
  ```
- **git version (recommended — gets you Ctrl+R / Ctrl+T / Alt+C keybindings reliably)**:
  ```bash
  git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
  ~/.fzf/install --key-bindings --completion --no-update-rc
  ```

## 4. Install nvm and pyenv (referenced in `.zshrc`)

```bash
# nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash

# pyenv (build deps first)
sudo apt install -y make libssl-dev zlib1g-dev libbz2-dev libreadline-dev \
  libsqlite3-dev libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
  libffi-dev liblzma-dev
curl -fsSL https://pyenv.run | bash
```

## 5. Drop in the `.zshrc` and switch shell

```bash
# copy your .zshrc into $HOME, then:
chsh -s "$(which zsh)"
```

Log out and back in (or open a new terminal). `echo $SHELL` should print `/usr/bin/zsh`.

---

## 6. Verify each plugin works

Open a fresh zsh session, then:

```bash
# zsh + oh-my-zsh loaded
echo $ZSH                        # /home/you/.oh-my-zsh
echo $ZSH_VERSION                # 5.x.x

# git plugin — aliases should exist
alias | grep -E '^gst=|^gco=|^gp='

# zsh-syntax-highlighting — type an invalid then valid command:
foobarbaz    # should render RED as you type
ls           # should render GREEN as you type
# (don't press enter; just observe the color)

# zsh-autosuggestions — after running `ls` once, retype `l` and you should see
# a grey ghost-suggestion completing to `ls`. Right-arrow accepts.

# history-substring-search — type part of a past command, press ↑
# → should jump only to matches. If ↑ does nothing, see the note below.

# fzf — Ctrl+R = fuzzy history, Ctrl+T = fuzzy file, Alt+C = fuzzy cd
type fzf                         # /usr/bin/fzf or ~/.fzf/bin/fzf

# nvm + pyenv loaded
type nvm                         # "nvm is a shell function"
pyenv --version
```

### Gotcha: history-substring-search arrow keys

Oh-my-zsh **doesn't auto-bind ↑/↓ on Linux** (only macOS gets it out of the box). If step 6 shows ↑ isn't filtering, append this to `.zshrc` after `source $ZSH/oh-my-zsh.sh` or `source ~/.zshrc`:

```bash
bindkey '^[[A' history-substring-search-up
bindkey '^[[B' history-substring-search-down
```
