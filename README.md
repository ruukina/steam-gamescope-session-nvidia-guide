# Running Steam in a gamescope session on Linux with NVIDIA GPUs

🌐 English | [한국어](README.ko.md)

- This guide explains how to run Steam in SteamOS mode, in its own gamescope
  session, on Linux with an NVIDIA GPU.
- The install commands are for Arch Linux.
- All the work in this repository was done by Claude, Anthropic's AI model.

## Why a gamescope session

For HDR, Steam screenshots and Steam game recording to all work, gamescope has to
run as its own session, with Steam running inside it. On GNOME and KDE, there is
no way to run a game that makes all three work.

| Environment | How the game runs | HDR | Screenshots | Recording | Reason for the failure |
|---|---|---|---|---|---|
| GNOME, KDE | Directly (XWayland) | X | O | O | No HDR output in XWayland |
| GNOME, KDE | On Wayland | O | O | X | No Steam recording of Wayland games |
| GNOME | In gamescope | X | O | O | A feature that gamescope needs for HDR is missing in GNOME |
| KDE | In gamescope | O | X | O | Broken colors in screenshots |
| **gamescope session** | **Directly** | **O** | **O** | **O** | |

- Running through gamescope corrupts screenshots on both GNOME and KDE. Setting
  `DISABLE_GAMESCOPE_WSI=1` prevents this, but then HDR no longer works on KDE, where it otherwise
  does. In the table, GNOME was tested with this variable and KDE without it.
- Running on Wayland was not tested on KDE. The result is assumed from GNOME.

## Preparation

1. Enable the `multilib` repository by uncommenting these two lines in
   `/etc/pacman.conf`.

   ```
   [multilib]
   Include = /etc/pacman.d/mirrorlist
   ```

   ```
   sudo pacman -Syu
   ```

2. Install the required packages.

   ```
   sudo pacman -S base-devel git steam nvidia-open nvidia-utils lib32-nvidia-utils libva-nvidia-driver mangohud
   ```

   | Package | Purpose |
   |---|---|
   | `base-devel`, `git` | Building AUR packages and the modified gamescope |
   | `steam` | Steam client |
   | `nvidia-open`, `nvidia-utils`, `lib32-nvidia-utils` | NVIDIA driver and its libraries for 64-bit and 32-bit games |
   | `libva-nvidia-driver` | Video decoding on NVIDIA (video playback in Steam may be slow without it) |
   | `mangohud` | Performance overlay of SteamOS mode |

3. Build and install `gamescope-nvidia`, a gamescope modified for NVIDIA GPUs.

   ```
   git clone https://github.com/ruukina/gamescope-nvidia-pkgbuild.git
   cd gamescope-nvidia-pkgbuild
   makepkg -si
   cd ..
   ```

   - It replaces the official `gamescope`, so answer `y` when pacman asks to remove
     `gamescope`.
   - It is not in the official repositories, so you have to build it again yourself
     when a new version is released.

   `gamescope-nvidia` has the following changes. ([Details](https://github.com/ruukina/gamescope/blob/HEAD/.github/README.md))

   - Fix for screen corruption at 4K on NVIDIA
   - Fix for game slowdown while recording at 4K
   - Setting to limit the recorded frame rate

4. Install the gamescope session packages from the AUR. An AUR helper such as `yay`
   is required.

   ```
   yay -S gamescope-session-git gamescope-session-steam-git
   ```

## Session settings

The file `~/.config/gamescope-session-plus/sessions.d/steam` sets how the gamescope
session runs. The following example runs Steam in SteamOS mode on a 4K monitor.
Change the resolution and other values to match your setup.

```
export CLIENTCMD="steam -gamepadui -steamos3"
SCREEN_WIDTH=3840
SCREEN_HEIGHT=2160
ADAPTIVE_SYNC=1
gamescope_drm_gbm_scanout=1
gamescope_pipewire_max_fps=60
```

`CLIENTCMD` is the command that starts Steam. Its default in
`gamescope-session-steam-git` is `steam -gamepadui -steamos3 -steampal -steamdeck`,
but only `-gamepadui` and `-steamos3` make a difference.

| Option | Role |
|---|---|
| `-gamepadui` | Starts in Big Picture |
| `-steamos3` | Runs in SteamOS mode |
| `-steamdeck` | Behavior for the Steam Deck (no difference when `-steamos3` is set) |
| `-steampal` | Not used by the current Steam client |

See [Known issues](KNOWN_ISSUES.md) for the reasons to keep SteamOS mode.

The other variables are as follows.

| Variable | Role |
|---|---|
| `SCREEN_WIDTH`, `SCREEN_HEIGHT` | Screen resolution (native resolution of the monitor if not set) |
| `ADAPTIVE_SYNC` | Enables VRR (delete the line to disable it) |
| `gamescope_drm_gbm_scanout` | Prevents screen corruption on NVIDIA GPUs (required at 4K) |
| `gamescope_pipewire_max_fps` | Limit on the recorded frame rate (match the recording FPS in Steam) |

See [gamescope-session](https://github.com/OpenGamingCollective/gamescope-session#user-configuration) for more variables. That document puts them in
`~/.config/environment.d/`, which also affects desktop sessions. If you use a desktop
session as well, it is better to put them in the file above.

## Run

Choose the `Steam Big Picture` session on the login screen.

## Additional settings (optional)

### Performance overlay (MangoHud) at the top right

The performance overlay of SteamOS mode is always at the top left. To show it at the top
right, create `~/.config/MangoHud/presets.conf` with the following content.

```
[preset 1]
inherit
position=top-right

[preset 2]
inherit
offset_x=2700

[preset 3]
inherit
position=top-right

[preset 4]
inherit
position=top-right
```

- `preset 2` spans the whole top of the screen, so aligning it to the right has no
  effect. `offset_x` moves it to the right instead.
  - A good value is the horizontal resolution of the session minus 1140. At 4K, it is
    3840 - 1140 = 2700.
- `inherit` keeps the original items of the preset.
- See [Known issues](KNOWN_ISSUES.md) for why the position cannot be changed in Steam.

### Removing the black rectangles around Steam popups

On NVIDIA GPUs, Steam popups such as the screenshot notification have a black rectangle
around them.

Follow these steps to load [steam-nvtfp](https://github.com/alessandrorebosio/steam-nvtfp), an unofficial
program, into Steam.

1. Download the source and build it.

   ```
   sudo pacman -S --needed vulkan-headers vulkan-icd-loader libglvnd mesa libxcb libx11 libxdamage libxfixes libxext
   git clone -b v0.2.0 https://github.com/alessandrorebosio/steam-nvtfp.git
   cd steam-nvtfp
   make
   cd ..
   ```

2. Change `CLIENTCMD` in `~/.config/gamescope-session-plus/sessions.d/steam` as follows.

   ```
   export CLIENTCMD="env LD_PRELOAD=/path/to/steam-nvtfp/build/steamwebhelper-nv-tfp-vk.so steam -gamepadui -steamos3 -cef-force-gpu -cef-disable-xcomposite-workaround"
   ```

See [Known issues](KNOWN_ISSUES.md#black-rectangles-appear-around-steam-popups) for cautions and details.

### Steam client on the desktop

Switching between SteamOS mode and desktop mode changes the update channel and the
location of shader caches and saves. This can cause unnecessary downloads and separate
saves for each mode.

Follow these steps to run Steam on the desktop with the `-steamdeck` option.

Create `~/.local/bin/steam` with the following content.

```
#!/bin/sh
exec /usr/bin/steam -steamdeck "$@"
```

Make it executable, and make the Steam icon in the application list run this file.

```
chmod +x ~/.local/bin/steam
mkdir -p ~/.local/share/applications
sed "s#^Exec=/usr/bin/steam#Exec=$HOME/.local/bin/steam#" /usr/share/applications/steam.desktop \
  > ~/.local/share/applications/steam.desktop
```

For desktop icons and game shortcuts, replace `steam` in the `Exec` line with the full path
of this file.

See the [update](KNOWN_ISSUES.md#steam-installs-its-update-again-when-switching-between-a-gamescope-session-and-the-desktop) and [data location](KNOWN_ISSUES.md#game-settings-and-saves-are-separate-in-a-gamescope-session-and-on-the-desktop) items in Known issues for details.

### Extension to choose the session first on the login screen (GDM)

With an extension that lets you choose the session first on the GNOME Display Manager
(GDM) login screen, you can easily switch between a desktop session and the gamescope
session for games.

```
git clone https://github.com/ruukina/gdm-session-picker-extension.git
sudo gdm-session-picker-extension/install.sh
```

See [gdm-session-picker-extension](https://github.com/ruukina/gdm-session-picker-extension) for more about the extension.
