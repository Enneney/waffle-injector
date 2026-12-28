# waffle bathwater

**A free Windows utility for managing Roblox FFlags, presets, macros and quick keys.**

waffle bathwater is a lightweight desktop companion for Roblox on Windows. Browse and edit Roblox FFlags from one clean interface, apply curated presets, record macros, bind quick keys, and launch Roblox when you need it.

[**Download the latest release**](https://github.com/kuunah/waffle-bathwater/releases/latest)

> This repository hosts documentation, screenshots and release downloads only. **Source code is not published.** Released builds are closed-source.

![waffle bathwater Home](screenshots/home.png)

## Download

Head to [Releases](https://github.com/kuunah/waffle-bathwater/releases/latest) and download the latest `waffle-bathwater-1.0.0-win64.zip`. It contains one file: `waffle bathwater native.exe`.

Current release: **v1.3.1** (2026-12-28)

| File | Size | SHA-256 |
| --- | ---: | --- |
| `waffle-bathwater-1.0.0-win64.zip` | 24,184,589 bytes | `ae1481d9f0e9db39f891531d01c4331066fc561da78639aa2fc033972f2a1838` |
| `waffle bathwater native.exe` (inside zip) | 24,377,344 bytes | `b7d0937e1f5ae590889ae3e3013eff525bd7d1f9eb59425ff3f9341cb94165c9` |

There is no key, license or activation step — the app is free to use.

## Features

- **Free** — no key, account, license or activation required.
- **FFlag browser** — search available Roblox FFlags, inspect values, and save changes from one place. Undo a single change or the whole session.
- **Import flags** — load a JSON or TXT list of flags and apply it together (Home, the FFlags toolbar, the three-dot menu or `Ctrl+I`).
- **Presets** — curated community packs and custom presets for common setups; review every flag before applying.
- **Cleaner** — tidy flag files and roll back session changes.
- **Macros** — record and replay input macros with global hotkeys, plus an AHK import converter.
- **Quick keys** — bind almost any key or mouse button to a flag toggle or value.
- **Roblox launcher** — open the Roblox player and connect when you are ready.
- **Automatic updates** — flag data sync and in-app updates verified with SHA-256.
- **Personalisation** — warm graphite themes, six accent colours, background images with per-wallpaper Delete, and optional Discord Rich Presence.

## Screenshots

| FFlags | Settings |
| --- | --- |
| ![FFlags](screenshots/fflags.png) | ![Settings](screenshots/settings.png) |

| Presets | Macros |
| --- | --- |
| ![Presets](screenshots/presets.png) | ![Macros](screenshots/macros.png) |

| Guides | Background support |
| --- | --- |
| ![Guides](screenshots/guides.png) | ![Home with background](screenshots/home-background.png) |

## Getting started

1. Download `waffle-bathwater-1.0.0-win64.zip` from [Releases](https://github.com/kuunah/waffle-bathwater/releases/latest).
2. Extract it to an empty folder.
3. Run `waffle bathwater native.exe`.
4. Press **Launch Roblox** in the header, or start Roblox normally and press **Connect**.
5. Open **FFlags** to search for a flag and save a new value while Roblox is open.

The app is portable: settings, backgrounds, quick keys and macros are stored per Windows user in your local app data.

### Requirements

- Windows 10 or 11 (x64)
- Roblox Player for Windows
- Internet connection for presets, flag data updates, and app updates

## Good to know

- **Free, no key needed.** No license, account or activation is required.
- **Updates are optional and verified.** The app checks the release feed after launch (and every 4 hours, or from Settings → Updates). “Update in place now” downloads the new build, verifies its SHA-256, replaces the EXE and relaunches. If the EXE is locked or running from a ZIP, the update is installed to `%LOCALAPPDATA%\waffle-bathwater\app` and started from there.
- **Unsigned build.** Windows may show a standard “unknown publisher” prompt for apps that are not code-signed. Compare the SHA-256 above if you want to confirm you have the official file.
- **Only download releases from this repository.** Copies from other folders or re-uploads may be older or modified.
- **Closed source.** Source code is not included in this repository or in the ZIP.
- **Use responsibly.** Use waffle bathwater only with Roblox sessions and accounts you control, and follow Roblox’s Terms of Use and applicable rules.

## FAQ

**Is it really free?**  
Yes. No key, license or activation is required.

**Where is the source code?**  
Not published. This repository contains only documentation, screenshots and release downloads.

**Does it work when Roblox updates?**  
The app keeps bundled flag data, syncs published updates automatically, and can refresh data locally when a newer Roblox build is detected.

**I found a bug / want to report something**  
Open an issue in the [Issues](https://github.com/kuunah/waffle-bathwater/issues) tab. Please include your app version and what you were doing when it happened.

## Links

- Releases: <https://github.com/kuunah/waffle-bathwater/releases>
- Issues: <https://github.com/kuunah/waffle-bathwater/issues>

## Disclaimer

waffle bathwater is an independent community project and is not affiliated with, endorsed by, or sponsored by Roblox Corporation. Roblox is a trademark of Roblox Corporation.

This project is closed source. See [NOTICE.md](NOTICE.md) for terms.
