<div align="center">

<img src="assets/logo.png" alt="DONA logo" width="120">

# DONA

**A music player with a built-in visualizer.**

[![Latest version](https://img.shields.io/github/v/release/Safidy-Mahefa/dona-releases?label=version&color=2f7d6d)](https://github.com/Safidy-Mahefa/dona-releases/releases/latest)
![Windows 64-bit](https://img.shields.io/badge/Windows-64--bit-0078D6)
![Made in Madagascar](https://img.shields.io/badge/Made_in-Madagascar-555) <img src="https://flagcdn.com/mg.svg" alt="Flag of Madagascar" height="16">

[Français](README.md) · **English**

[**Download the latest version**](https://github.com/Safidy-Mahefa/dona-releases/releases/latest)

</div>

> **About this repository.** It publishes the official DONA installers and release notes. The source code is private.

<!-- Main screenshot-->
<p align="center"><img src="assets/capture-principale.png" alt="DONA playing with a visual" width="860"></p>

## Overview

DONA plays music and turns it into images. While a track plays, visuals react to the sound: to the rhythm, the bass, the highs.

It is a music player first: import your files, build playlists, listen. The visualizer is built in. Each visual is a preset that you can pick, edit, share, then export as a video.

DONA runs entirely on your computer: no account, no ads, no data sent anywhere.

## Features

- **Player and playlists.** Plays MP3, WAV, FLAC and OGG files, with playlists, an equalizer, speed control and bookmarks.
- **Layered visuals and presets.** A gallery of ready-to-use presets. Each preset stacks layers (background, particles, spectrum…) that you adjust one by one.
- **Preset creation.** Edit a preset, add a background image or video, tune every parameter. Built-in presets are protected: any change is saved to a copy in "My presets".
- **Import and export of `.dona` presets.** A `.dona` file holds a preset and its media. Send the file to share a visual.
- **Video export.** MP4 rendering up to 4K, with formats ready for YouTube, TikTok, Reels, Shorts, Instagram and X, at 24, 30 or 60 frames per second.
- **French and English interface**, following the Windows language, with a light or dark theme matching the system setting.

<!-- Screenshots: assets/capture-presets.png, assets/capture-edition.png, assets/capture-export.png -->
<p align="center">
  <img src="assets/capture-presets.png" alt="Preset gallery" width="280">
  <img src="assets/capture-edition.png" alt="Editing a preset" width="280">
  <img src="assets/capture-export.png" alt="Video export" width="280">
</p>

## Download

1. Open the [releases page](https://github.com/Safidy-Mahefa/dona-releases/releases/latest).
2. Under **Assets**, download `DONA-amd64-installer.exe`.

**Check the file (optional).** The notes of each release list the installer's SHA-256 hash. To compute it, open PowerShell in the download folder:

```powershell
Get-FileHash .\DONA-amd64-installer.exe -Algorithm SHA256
```

Both values must match.

## Requirements

- Windows 10 or Windows 11, **64-bit**
- A graphics card that supports WebGL 2, which covers almost every recent PC.
- **Microsoft Edge WebView2.** It is already present on most PCs. If it is missing, Windows or the installer offers to download it: accept, and keep an internet connection for that step.

## Installation and updates

**Install**

1. Run `DONA-amd64-installer.exe`.
2. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. This screen appears because the installer is not digitally signed yet.
3. Read and accept the license agreement (EULA) to continue.
4. Choose the install folder, then finish. A shortcut is created on the Desktop and in the Start menu.

The installer is shown in French or English depending on the Windows language.

**Update.** Download the new version and run its installer: it installs over the previous one. Presets, media and settings are kept.

**Uninstall.** Windows Settings, then Apps, then DONA.

## Quick start

1. **Import music.** Add files (MP3, WAV, FLAC, OGG) to the playlist. Playback starts with the default preset.
2. **No music files?** Turn on **loopback** mode (your computer's sound) or **microphone** mode in Settings. Only one mode at a time, and both switch off as soon as a file is played or imported.
3. **Change preset** in the Presets section.
4. **Edit the preset**: adjust layers, add a background image or video. Changes to a built-in preset are saved in "My presets".
5. **Export a video.** Choose the format, resolution and frame rate, then start the export. Export works with a music file, not in loopback or microphone mode.

## Changelog

The full history is in [Releases](https://github.com/Safidy-Mahefa/dona-releases/releases).

**1.0.0 — first public release.** Music player with playlists, preset gallery, layer editing with background images and videos, import and export of `.dona` presets, loopback and microphone modes, MP4 video export up to 4K.

## Support

To report a bug or suggest an idea, [open an Issue](https://github.com/Safidy-Mahefa/dona-releases/issues/new/choose) in this repository, or write to [safidymahefa03@gmail.com](mailto:safidymahefa03@gmail.com).

For a bug, please include if possible:

- the DONA version;
- the Windows version;
- the steps to reproduce the problem;
- what you expected and what happened;
- the `dona.log` file from `%AppData%\DONA\logs`, and `crash.log` if the app closed by itself.

This repository does not contain DONA's code: pull requests are not accepted here.

## Security

To report a security vulnerability, do not open a public Issue. Write to [safidymahefa03@gmail.com](mailto:safidymahefa03@gmail.com) with "Security" in the subject, with the DONA version and the steps to reproduce the problem.

## License and credits

© 2026 Safidy Mahefa. All rights reserved.

DONA is **free, proprietary** software for personal, non-commercial use. Sharing the official installer, unmodified and free of charge, is allowed. Modifying or reverse engineering the software is prohibited. Full terms are in the license agreement (EULA): [English](EULA.en.txt) · [français](EULA.fr.txt).

**Third-party components.** DONA uses, among others, the following libraries, each under its own license:
[Wails](https://github.com/wailsapp/wails) · [malgo / miniaudio](https://github.com/gen2brain/malgo) · [go-mp3](https://github.com/hajimehoshi/go-mp3) · [flac](https://github.com/mewkiz/flac) · [oggvorbis](https://github.com/jfreymuth/oggvorbis) · [tag](https://github.com/dhowden/tag) · [gorilla/websocket](https://github.com/gorilla/websocket) · [Gonum](https://github.com/gonum/gonum) · [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) · [Zod](https://github.com/colinhacks/zod)
