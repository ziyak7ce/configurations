# Kitty Terminal — Install, Configure, and Set as Default

A step-by-step guide for installing Kitty on Ubuntu/Debian, applying a custom config, and making it your default terminal (including the `Ctrl+Alt+T` shortcut).

---

## Table of Contents

1. [What is Kitty](#what-is-kitty)
2. [Install Kitty](#install-kitty)
3. [First-launch check](#first-launch-check)
4. [Apply the config](#apply-the-config)
5. [Make Kitty the default terminal](#make-kitty-the-default-terminal)
6. [Bind `Ctrl+Alt+T` to launch Kitty](#bind-ctrlaltt-to-launch-kitty)
7. [Verify](#verify)
8. [Troubleshooting](#troubleshooting)
9. [Uninstall](#uninstall)

---

## What is Kitty

Kitty is a fast, GPU-accelerated terminal emulator with tabs, splits, image support, and a plain-text config file (`kitty.conf`). It's actively maintained and works well on GNOME/Ubuntu without the visual lag of the default `gnome-terminal`.

Homepage: `https://sw.kovidgoyal.net/kitty/`

---

## Install Kitty

### Option 1 — apt (simplest, older version)

```bash
sudo apt update
sudo apt install kitty
```

This gets whatever version ships with your Ubuntu release. Fine for most people.

### Option 2 — official installer (latest version)

Recommended if you want the newest features/fixes:

```bash
curl -L https://sw.kovidgoyal.net/kitty/installer.sh | sh /dev/stdin
```

By default, this installs to `~/.local/kitty.app/`. Symlink it into your PATH and add desktop integration so it shows up in the launcher and can be set as default:

```bash
# Symlink the binary
ln -sf ~/.local/kitty.app/bin/kitty ~/.local/bin/

# Desktop entries (launcher icon + MIME types)
cp ~/.local/kitty.app/share/applications/kitty.desktop ~/.local/share/applications/
cp ~/.local/kitty.app/share/applications/kitty-open.desktop ~/.local/share/applications/

# Fix the Exec/Icon paths inside the .desktop files
sed -i "s|Icon=kitty|Icon=$HOME/.local/kitty.app/share/icons/hicolor/256x256/apps/kitty.png|g" \
  ~/.local/share/applications/kitty*.desktop
sed -i "s|Exec=kitty|Exec=$HOME/.local/kitty.app/bin/kitty|g" \
  ~/.local/share/applications/kitty*.desktop
```

Make sure `~/.local/bin` is in your PATH (it usually is by default on modern Ubuntu). Pick the block matching your shell:

**zsh + oh-my-zsh (what this machine uses):**

```zsh
# Option A — append to ~/.zshrc directly
echo $PATH | grep -q "$HOME/.local/bin" || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Option B — keep ~/.zshrc clean by using oh-my-zsh's custom directory
#   Files in $ZSH_CUSTOM (default ~/.oh-my-zsh/custom/) ending in .zsh are auto-sourced.
mkdir -p "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}"
cat > "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/path.zsh" <<'EOF'
export PATH="$HOME/.local/bin:$PATH"
EOF
source ~/.zshrc
```

**bash:**

```bash
echo $PATH | grep -q "$HOME/.local/bin" || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

## First-launch check

Launch Kitty once to confirm the install works and to auto-create its config directory:

```bash
kitty
```

Close it (`Ctrl+D` or `exit`). The config directory now exists at `~/.config/kitty/` (it's created on first launch even if empty).

---

## Apply the config

### 1. Open (or create) the config file

```bash
mkdir -p ~/.config/kitty
nano ~/.config/kitty/kitty.conf
```

(Use `vim`, `code`, or any editor you prefer instead of `nano`.)

### 2. Paste this content

```conf
# Shell — explicit, no ambiguity
shell /usr/bin/zsh

# Font
font_family      JetBrains Mono
font_size        13.0

# Copy/paste (confirm these work for you)
map ctrl+shift+c copy_to_clipboard
map ctrl+shift+v paste_from_clipboard

# Open new window with same working directory
map ctrl+shift+n new_os_window_with_cwd

# Tab management
map ctrl+shift+t new_tab_with_cwd
# map ctrl+shift+right next_tab
# map ctrl+shift+left  previous_tab
map ctrl+page_up   previous_tab
map ctrl+page_down next_tab


# Cursor
cursor_shape block
cursor_blink_interval 0

# No annoying bell
enable_audio_bell no

# Scrollback
scrollback_lines 20000

# Scrollbar
scrollbar always
scrollbar_width 1

# Fully clear screen + scrollback (terminfo lacks the E3 capability)
map ctrl+shift+k clear_terminal clear active
```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X` in nano; `:wq` in vim).

### 3. Prerequisites the config assumes

- **`/usr/bin/zsh`** — install if missing:
  ```bash
  which zsh || sudo apt install zsh
  ```
- **JetBrains Mono font** — install if missing:
  ```bash
  sudo apt install fonts-jetbrains-mono
  ```
  Or grab from `https://www.jetbrains.com/lp/mono/` and extract into `~/.local/share/fonts/`, then `fc-cache -fv`.

### 4. Reload

Close and reopen Kitty. Any open Kitty window can also hot-reload with `Ctrl+Shift+F5`.

---

## Make Kitty the default terminal

Different desktop environments handle "default terminal" differently. Here are the common approaches:

### On Ubuntu (Debian alternatives system) — most reliable

```bash
# Register kitty as an alternative (if you installed via option 2, use the full path)
sudo update-alternatives --install /usr/bin/x-terminal-emulator x-terminal-emulator "$(which kitty)" 50

# Interactively pick kitty
sudo update-alternatives --config x-terminal-emulator
```

You'll see a numbered list; pick the number next to `kitty` and press Enter.

Verify:
```bash
update-alternatives --query x-terminal-emulator | grep Value
```
Should show a path ending in `/kitty`.

### On GNOME (Ubuntu default)

The alternatives approach above handles most GNOME cases. If you specifically want file-manager "Open Terminal Here" and similar to use Kitty:

```bash
# Set kitty as the default terminal via xdg
xdg-settings set default-terminal-emulator kitty.desktop
```

Verify:
```bash
xdg-settings get default-terminal-emulator
```

### On XFCE / KDE / others

- **XFCE**: `xfce4-settings-manager` → Default Applications → Utilities → Terminal Emulator → Kitty
- **KDE**: `System Settings` → Default Applications → Terminal Emulator → Other → set to `kitty`

---

## Bind `Ctrl+Alt+T` to launch Kitty

Ubuntu's default `Ctrl+Alt+T` is hardwired to `gnome-terminal`. Change it in GNOME Settings:

1. Open **Settings** → **Keyboard** → **Keyboard Shortcuts** → **View and Customize Shortcuts** → **Custom Shortcuts**
2. Click **+** at the bottom
3. Fill in:
   - **Name**: `Kitty`
   - **Command**: `kitty` (or full path `/home/vryno/.local/kitty.app/bin/kitty` if you used the official installer and `kitty` isn't in root's PATH)
   - **Shortcut**: press `Ctrl+Alt+T` when prompted. GNOME may say the shortcut is in use — pick "Replace" to override the built-in.
4. Click **Add**.

CLI equivalent (GNOME):
```bash
# Create a custom keybinding via gsettings
gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings \
  "['/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/']"

gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ name 'Kitty'
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ command 'kitty'
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ binding '<Ctrl><Alt>t'
```

---

## Verify

1. **Config loaded?**
   Open Kitty and check that the shell is zsh, font is JetBrains Mono 13pt, and `Ctrl+Shift+K` clears the screen.

2. **Default terminal?**
   ```bash
   xdg-settings get default-terminal-emulator
   update-alternatives --query x-terminal-emulator | grep Value
   ```
   Both should point to kitty.

3. **`Ctrl+Alt+T` shortcut?**
   Press it from any desktop context — Kitty should open, not `gnome-terminal`.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `kitty: command not found` after official installer | Add `~/.local/bin` to PATH. **zsh**: `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc`. **bash**: same with `~/.bashrc`. Oh-my-zsh users: prefer dropping a file into `$ZSH_CUSTOM/path.zsh` — see the [Install](#install-kitty) section. |
| Font looks wrong / falls back to a monospace default | JetBrains Mono not installed. Run `sudo apt install fonts-jetbrains-mono` and `fc-cache -fv` |
| `shell /usr/bin/zsh` fails to start | zsh not installed (`which zsh`) or the path is different — update the config to the actual path |
| Config edits don't apply | Hard-reload with `Ctrl+Shift+F5` inside Kitty, or close and reopen |
| Kitty doesn't appear in "Default Applications" list | The `.desktop` file wasn't installed — copy it from `~/.local/kitty.app/share/applications/kitty.desktop` to `~/.local/share/applications/` and fix the `Exec=`/`Icon=` paths (see install Option 2) |
| `Ctrl+Alt+T` still opens gnome-terminal | GNOME cached the old binding. Log out and back in, or run `gsettings reset org.gnome.settings-daemon.plugins.media-keys terminal` before re-adding the custom shortcut |
| `sudo update-alternatives` says "no alternatives for x-terminal-emulator" | Register it first with the `--install` command shown above |

---

## Uninstall

### If installed via apt

```bash
sudo apt remove kitty
```

### If installed via the official installer

```bash
rm -rf ~/.local/kitty.app
rm -f ~/.local/bin/kitty
rm -f ~/.local/share/applications/kitty*.desktop
```

### Remove config too

```bash
rm -rf ~/.config/kitty
```

### Reset default terminal

```bash
sudo update-alternatives --remove x-terminal-emulator "$(which kitty 2>/dev/null || echo /usr/bin/kitty)"
xdg-settings set default-terminal-emulator gnome-terminal.desktop
```

---

## Reference Links

- Kitty docs: `https://sw.kovidgoyal.net/kitty/`
- All config options: `https://sw.kovidgoyal.net/kitty/conf/`
- Keyboard shortcuts reference: `https://sw.kovidgoyal.net/kitty/actions/`
- JetBrains Mono: `https://www.jetbrains.com/lp/mono/`
