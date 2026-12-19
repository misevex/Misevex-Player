<div align="center">

# Misevex Player

**A music player for Windows 10 and Windows 11**

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6)
![Architecture](https://img.shields.io/badge/architecture-x64-555555)

[Download for Windows](https://github.com/misevex/Misevex-Player/releases/download/v1.0.0/Misevex-Player-Setup-1.0.0-x64.exe) · [All releases](https://github.com/misevex/Misevex-Player/releases) · [راهنمای فارسی](README.fa.md) · [Report a bug](https://github.com/misevex/Misevex-Player/issues/new/choose)

Created by **Misevex — Mobin**

</div>

## About

Misevex Player plays music stored on your computer. Add music folders from the app or open an audio file through the Windows **Open with** menu.

This repository distributes the Windows installer and documentation. Application source code is not included.

## Screenshots

Actual screenshots of Misevex Player 1.0.0 in its initial state: empty library, no playback history and default equalizer settings. Captured directly from the app without a mouse pointer.

### Home and playback

![Misevex Player initial home screen with an empty library](assets/screenshots/home.png?v=initial)

### Music library

![Empty local music library in the initial app state](assets/screenshots/library.png?v=initial)

### Equalizer

![Default nine-band equalizer with all bands at zero](assets/screenshots/equalizer.png?v=initial)

### Playlists

![Empty playlist workspace and idle player](assets/screenshots/playlists.png?v=initial)

## Features

| Feature | What you get |
| --- | --- |
| Local music library | Add multiple music folders, refresh the library and search local tracks. |
| Home screen | Browse recently added music, recently played tracks and a Continue listening card showing the saved playback position. |
| Playback controls | Play/pause, previous/next track, seeking, volume, shuffle and repeat. |
| Album artwork | View available cover art alongside the current track and library entries. |
| Audio visualization | A live waveform-style visualization during playback. |
| Playlists | Create playlists and organize songs from your local library; search within playlist songs. |
| Nine-band equalizer | Adjust 62 Hz–16 kHz bands, switch the equalizer on/off and move nearby sliders together. |
| Sound presets | Custom, Flat, Bass boost, Treble boost, Vocal and Rock. |
| Audio output | Open the speaker/headphone output chooser from the player. |
| Live lyrics | View synchronized lyrics where available, use Find lyrics or load a lyrics file. The observed lyrics provider is LRCLIB. |
| Offline playback | Play music stored on your computer without an internet connection. Online lyrics lookup requires internet access; availability depends on the track/provider. |
| Windows integration | Open audio files through the Windows **Open with** menu; optionally create a desktop shortcut during setup. |

See the [changelog](CHANGELOG.md) for version information.

## Requirements

- Windows 10 or Windows 11, 64-bit.
- Microsoft Edge WebView2 Runtime. If it is missing, the installer needs an internet connection to download it.
- Local music playback works offline.

## Installation

1. Download `Misevex-Player-Setup-1.0.0-x64.exe` using the link above or from **Releases → Assets**. GitHub's automatic source archives are repository documents, not the application installer.
2. Run the installer and select an installation folder.
3. Keep **Create a desktop icon** enabled if you want a desktop shortcut.
4. Launch Misevex Player from the desktop or Start menu.
5. Select **Add music folder** to add your music.

You can also right-click an audio file and select **Open with → Misevex Player**.

## Uninstallation

Open Windows **Settings → Apps → Installed apps**, select Misevex Player and uninstall it.

## Verify the download

Run this command in PowerShell from the download folder:

```powershell
Get-FileHash .\Misevex-Player-Setup-1.0.0-x64.exe -Algorithm SHA256
```

Expected SHA-256 for version 1.0.0:

```text
E845F04CACDB9C1608866BCAAE84C04C9897EB5ECABDC74F4C27086198914D58
```

The checksum verifies that the file matches this distribution; it is not a code signature.

## Feedback

Use this repository's **Issues** tab for bugs and feature requests. Include your Windows version, app version, steps to reproduce and any error message. Remove personal information from screenshots and logs.

## Distribution

No open-source license is granted by this repository. Third-party components remain subject to their own licenses.
