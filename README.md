# Zodex Sentinel

AFK automation for Roblox **Tower Defense Simulator**, created by **Ziadod**.
It joins matches, places and upgrades towers from a strategy, collects rewards,
recovers from disconnects and crashes, and keeps going overnight.

## Install

The easiest way is through **[Zodex](https://github.com/Ziadod/Zodex)**:
open Zodex, find **Zodex Sentinel** under **Zodex Addons** and click it.
Zodex downloads the latest release, installs it and opens it for you.
AutoHotkey doesn't need to be installed. Updates and uninstalling are
handled from the same place.

To install manually instead, download the zip from
[Releases](https://github.com/Ziadod/Zodex-Sentinel/releases/latest), extract the
whole folder somewhere permanent, and run `Main.ahk` with AutoHotkey v2 (64-bit).

## Requirements

- Windows 10 or 11 (64-bit)
- Roblox with Tower Defense Simulator opened at least once
- Display scale 100% and a 1920x1080 screen (1366x768 and 1280x720 also work)
- English text recognition installed (Windows Settings > Time & language > Language)

## Getting started

1. Follow the first-time setup. It checks your game settings, lets you pick public
   or private servers, tunes performance, and sets up optional Discord notifications.
2. Pick a strategy on the **Dashboard** or in the **Library**, open Roblox, and press
   **F1** to start. **F2** stops.

## Your data

Settings, strategies and logs are kept in `%AppData%\Zodex Sentinel`.

## Privacy

Zodex Sentinel has no telemetry. Its only network traffic is to the Discord
webhook URL you enter, plus `roblox://` links to join the game.

## License

Zodex Sentinel is a modified version of Ultimate Macro by Darksen and contributors,
released under the GNU GPL v3. See `LICENSE` and `THIRD-PARTY-NOTICES.txt`.
