# Known issues

🌐 English | [한국어](KNOWN_ISSUES.ko.md)

## Steam does not show the desktop mode performance monitor inside gamescope

Steam does not run the performance monitor of desktop mode inside gamescope. This is
also the case in a gamescope session when only `-gamepadui` is set, because Steam then
runs Big Picture in desktop mode. If you need a performance display, add `-steamos3`
and use the performance overlay of SteamOS mode.

- **Condition:** Steam runs inside gamescope.
- **Symptom:** The desktop mode performance monitor does not appear even when it is
  turned on. Its position and item settings have no effect either.
- **Cause:** The desktop mode performance monitor is drawn by `gameoverlayui`, an
  overlay program that Steam starts separately for each game. Just before starting it,
  the Steam client checks whether it is running in gamescope, and does not start it if
  so. The check uses `GAMESCOPE_WAYLAND_DISPLAY`, an environment variable set by
  gamescope.
- **How to check:** Run the following command while a game is running. It prints a
  process on a regular desktop, and nothing in a gamescope session.

  ```
  pgrep -a gameoverlayui
  ```

- **Solution:** Run Steam with `-gamepadui -steamos3` and use the performance overlay of
  SteamOS mode. When Steam is running in SteamOS mode,
  `~/.local/share/Steam/logs/systemperfmanager.txt` has the following log.

  ```
  Using mangoapp: 1
  ```

## The SteamOS mode performance overlay does not appear

- **Condition:** The `mangohud` package is missing, or Steam runs in SteamOS mode outside
  a gamescope session.
- **Symptom:** The performance overlay does not appear even when it is turned on in
  Steam.
- **Cause:** The performance overlay of SteamOS mode is drawn by `mangoapp` from the
  `mangohud` package. `mangoapp` is started by `gamescope-session-git` when the session
  starts, not by Steam. `mangohud` is an optional dependency of `gamescope-session-git`,
  so you have to install it yourself.
- **Solution:** Install the gamescope session and `mangohud`.

  ```
  yay -S gamescope-session-git gamescope-session-steam-git mangohud
  ```

  Log out, then choose the `Steam Big Picture` session on the login screen to run Steam.

## The SteamOS mode performance overlay is always at the top left

- **Condition:** The performance overlay of SteamOS mode is used in a gamescope session.
- **Symptom:** The overlay appears at the top left, and its position cannot be changed in
  Steam. It can overlap with game UI or the DLSS indicator in the same place.
- **Cause:** Steam passes `mangoapp`, which draws the overlay, only the `preset` number
  for the "Performance Overlay Level", and not a position.
- **Solution:** Set the position of each `preset` in `~/.config/MangoHud/presets.conf` and
  restart the session. See the [guide](README.md) for the content.

## "Switch to Desktop" does not work in a gamescope session

- **Condition:** Steam runs in desktop mode in a gamescope session.
- **Symptom:** "Switch to Desktop" is shown in the power menu, but choosing it does not
  end Steam or the session.
- **Cause:** Steam seems to handle this request only in SteamOS mode.
- **Solution:** Run Steam with `-gamepadui -steamos3`.

## Steam installs its update again when switching between a gamescope session and the desktop

- **Condition:** Steam is used in SteamOS mode in a gamescope session and in desktop mode
  on the desktop.
- **Symptom:** When you start Steam after returning to the desktop, it takes tens of
  seconds to install an update and restart.
- **Cause:** The two modes use different update channels. SteamOS mode changes the channel
  to `steamdeck_stable`. Desktop mode does not find this channel in its list and goes back
  to the regular one.
- **How to check:** `~/.local/share/Steam/logs/bootstrap_log.txt` has the following log.

  ```
  Client beta changed from 'steamdeck_stable' to ''
  ```

- **Solution:** Run Steam on the desktop with `-steamdeck` so that it also uses the
  `steamdeck_stable` channel. The channel then stays the same, and the problem does not
  occur. See the [guide](README.md#steam-client-on-the-desktop) for the steps.

## Game settings and saves are separate in a gamescope session and on the desktop

- **Condition:** Steam is used in SteamOS mode in a gamescope session and in desktop mode
  on the desktop, and games are installed on an additional drive instead of the drive
  where Steam is installed.
- **Symptom:** Switching between the two modes causes the following problems.
  - Settings and saves of Proton games differ between the modes. For games that use Steam
    Cloud, starting Steam in the other mode may upload the saves of that mode and overwrite
    more recent saves in the cloud.
  - Shader caches may be downloaded again unnecessarily after you switch.
- **Cause:** Desktop mode keeps Proton data (`compatdata`) and shader caches
  (`shadercache`) on the drive where the game is installed, while SteamOS mode keeps them
  on the drive where Steam is installed. Shader caches seem to be downloaded again because
  Steam does not track their versions separately for each location.
- **How to check:** `steamapps/compatdata` on the drive where Steam is installed and on
  the additional drive both have a folder with the app ID of the same game.
- **Solution:** Run Steam on the desktop with `-steamdeck` so that it also uses the drive
  where Steam is installed. Both modes then use the same location, and the problem does not
  occur. See the [guide](README.md#steam-client-on-the-desktop) for the steps.
- **Related issue:** [steam-for-linux #12030](https://github.com/ValveSoftware/steam-for-linux/issues/12030)
  (a request to always store `compatdata` where Steam is installed)

## A recording is slow and choppy when played for the first time in a gamescope session

- **Condition:** A recording is played for the first time in Steam's player in a gamescope
  session.
- **Symptom:** The audio plays at normal speed, but the video is slow and falls out of
  sync. Playback stops to load now and then and resumes, but the problem repeats until the
  end of the video.
- **Cause:** Unknown
- **Workaround:** Stop the playback and play the same video again.

## Black rectangles appear around Steam popups

- **Condition:** A gamescope session is used on an NVIDIA GPU.
- **Symptom:** When a Steam popup such as the screenshot notification appears during a
  game, an area slightly larger than the popup is shown as a black rectangle. It is the
  margin of the window, which is meant to be transparent.
- **Cause:** The NVIDIA driver does not provide the `GLX_EXT_texture_from_pixmap` extension
  in Xwayland. Without it, Steam draws popups in windows that have no transparency.
- **How to check:** `~/.local/share/Steam/logs/webhelper.txt` has the following log. Steam
  on a regular desktop leaves the same log.

  ```
  Error: ThreadInit: GLX_EXT_texture_from_pixmap extension unavailable
  Failed to create output window. Falling back to system composer, previous mode: OpenGL
  ```

- **Confirmed on:** RTX 5080, `nvidia-open` driver
- **Solution:** A fix in the NVIDIA driver or Steam is needed.
- **Workaround:** [steam-nvtfp](https://github.com/alessandrorebosio/steam-nvtfp) provides the missing extension. It is an unofficial program
  that you build from source and load into Steam with `LD_PRELOAD`. Use it with care, as a
  Steam update can break it and it may cause problems in games that use anti-cheat software.
  See the [guide](README.md#removing-the-black-rectangles-around-steam-popups) for the steps.
- **Related issues:** [gamescope #2171](https://github.com/ValveSoftware/gamescope/issues/2171),
  [steam-for-linux #13372](https://github.com/ValveSoftware/steam-for-linux/issues/13372)
