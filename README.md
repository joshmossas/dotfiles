# Dotfiles

A centralized repository for managing and deploying configuration files on a new Linux installation.

## Structure
- `.config/i3/`: Configurations for the i3 window manager, including a custom multi-monitor workspace script.
- `.config/i3status/`: Configuration for the i3status status bar.
- `.Xresources`, `.icons/default/index.theme`, `.config/gtk-{3,4}.0/settings.ini`: Cursor theme (Yaru) and size (24). Without a GNOME settings daemon, each toolkit reads the cursor from a different place, so the same values are set in all of them. To change the size, update every file plus `$cursor_size` in the i3 config.
- `setup.sh`: A helper bash script to automatically and safely symlink configuration directories into your `$HOME/.config` folder.

## Installation / Setup

When setting up your new Linux machine, clone this repository and run the setup script:

```bash
# Clone the repository
git clone <your-repo-url> ~/dotfiles

# Change into the directory
cd ~/dotfiles

# Run the setup script
./setup.sh
```

### What the `setup.sh` script does:
1. Automatically creates any necessary parent directories in your `$HOME` folder.
2. Symlinks both nested configurations (e.g., `.config/i3`) and home-root configurations (e.g., `.bashrc`, `.prettierrc`) to their respective destinations.
3. Gracefully skips any configurations listed in the script that do not yet exist in your repository.
4. Safely backs up any existing directory, file, or conflicting symlink pointing elsewhere with a `.backup` suffix (e.g., `~/.config/i3.backup` or `~/.bashrc.backup`) to prevent any data loss.

---

## Dependencies

Before running i3 with these configurations, ensure the following dependencies are installed on your Linux machine:

### Core System Packages
Depending on your Linux distribution, install `i3`, `i3status`, `rofi` (application launcher & power menu), `xrandr` (multi-monitor layout setup), and `python3`:

- **Arch Linux:**
  ```bash
  sudo pacman -S i3-wm i3status rofi xorg-xrandr python
  ```
- **Ubuntu/Debian:**
  ```bash
  sudo apt update
  sudo apt install i3 i3status rofi x11-xserver-utils python3
  ```

### Python Dependencies
The i3 configuration utilizes a custom script (`.config/i3/smart_workspace.py`) to manage multi-monitor workspace layout offsets dynamically. It requires the `i3ipc` library:

```bash
# Install via pip
pip install i3ipc
```
*(Or install via your package manager if preferred, e.g., `sudo apt install python3-i3ipc` or `sudo pacman -S python-i3ipc`)*

### Optional & Feature Dependencies
The `.config/i3/config` file integrates several utilities for screenshots, audio, screen locking, autostarting services, and theming. Install the packages corresponding to the features you want to use:

| Feature / Purpose | Commands / Config Used | Arch Linux Package(s) | Ubuntu / Debian Package(s) |
| :--- | :--- | :--- | :--- |
| **Terminal** (`$mod+Return`) | `ptyxis` | `ptyxis` | `ptyxis` |
| **Screenshots to Clipboard** (`Print` / `$mod+Print`) | `maim`, `xclip` | `maim xclip` | `maim xclip` |
| **Screen Locking** (on suspend/idle) | `xss-lock`, `i3lock` | `xss-lock i3lock` | `xss-lock i3lock` |
| **Volume / Mic Media Keys** (`XF86Audio*`) | `pactl`, `killall` | `libpulse psmisc` | `pulseaudio-utils psmisc` |
| **Network System Tray Applet** | `nm-applet` | `network-manager-applet` | `network-manager-gnome` |
| **Secret / Keyring Daemon** | `gnome-keyring-daemon` | `gnome-keyring` | `gnome-keyring` |
| **XDG `.desktop` Autostart** | `dex` | `dex` | `dex` |
| **X11 Cursor & DPMS Utilities** | `xsetroot`, `xset`, `xrdb` | `xorg-xsetroot xorg-xset xorg-xrdb` | `x11-xserver-utils` |
| **Window & Bar Font** | `DejaVu Sans Mono` | `ttf-dejavu` | `fonts-dejavu-core` |
| **Cursor Theme Settings** | `gsettings`, `Yaru` cursor theme | `glib2 gsettings-desktop-schemas` *(+ `yaru-icon-theme` via AUR)* | `libglib2.0-bin gsettings-desktop-schemas yaru-theme-icon` |

#### Install all optional dependencies at once:

- **Arch Linux:**
  ```bash
  sudo pacman -S ptyxis maim xclip xss-lock i3lock libpulse psmisc network-manager-applet gnome-keyring dex xorg-xsetroot xorg-xset xorg-xrdb ttf-dejavu glib2 gsettings-desktop-schemas
  ```
- **Ubuntu/Debian:**
  ```bash
  sudo apt install ptyxis maim xclip xss-lock i3lock pulseaudio-utils psmisc network-manager-gnome gnome-keyring dex x11-xserver-utils fonts-dejavu-core libglib2.0-bin gsettings-desktop-schemas yaru-theme-icon
  ```
