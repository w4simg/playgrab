# 🎬 PlayGrab v1.4.1

**Universal Media Downloader, Converter & Built-in Player for Windows**

PlayGrab is a fast, modern desktop application that lets you download, convert, and play videos, shorts, playlists, clips, images, and audio from YouTube, TikTok, Instagram, Pinterest, Dailymotion, Twitter/X, Facebook, Twitch, and 1000+ supported sites — all with a single click.

![Version](https://img.shields.io/badge/Version-v1.4.1-blue?style=for-the-badge&logo=github)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows)
![Media Player](https://img.shields.io/badge/Player-Built--in%20VLC-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-Free-green?style=for-the-badge)

---

## 📥 Download PlayGrab

Choose your preferred format from [GitHub Releases](../../releases/latest):

| Download Link | Description | Recommended For |
|---|---|---|
| ⚡ **[Download PlayGrab Setup Wizard (`PlayGrab-v1.4.1-Setup.exe`)](../../releases/latest)** | Full Windows Installer with Start Menu & Desktop shortcuts | **Most Users** (Easy Install) |
| 🧰 **[Download Portable Executable (`PlayGrab-v1.4.1-Windows-x64.exe`)](../../releases/latest)** | Standalone executable — no setup required | USB drives / Portable |

> **Note**: FFmpeg is pre-bundled into the executable. Embedded playback uses VLC if installed on Windows, with automatic fallback to your default system media player.

---

## ✨ Features

- 🎥 **Universal Site Downloader**: High-speed downloads for YouTube, YouTube Shorts, Playlists, TikTok, Instagram, Pinterest (videos, `pin.it` links, and photo/GIF pins), Dailymotion, Twitter/X, Facebook, Twitch, Reddit, SoundCloud, Bandcamp, and 1000+ `yt-dlp` supported sites.
- 📋 **Batch Multi-URLs & Clip Trimming**: Paste multiple URLs or import a `.txt` list, and optionally trim downloads by `From` / `To` timestamps using FFmpeg.
- 🎚️ **Dynamic Quality & Size Inspector**: Lists real available video resolutions with estimated file sizes, plus audio codecs (MP3 320kbps, M4A, FLAC, WAV), custom filename templates, SponsorBlock sponsor removal, and browser cookies support (`Chrome`, `Edge`, `Firefox`, `Brave`).
- 🎬 **Built-in Media Player**: Playlist/folder queue (`Prev`/`Next`, `Loop`, `Shuffle`), embedded audio cover art, subtitle toggle (`C`), fullscreen mode (`F`/`Esc`), and full keyboard controls (`Space`/`K` Play-Pause, `←`/`→` ±5s, `J`/`L` ±10s, `↑`/`↓` Volume, `M` Mute, `S` Stop, `[`/`]` Speed `0.5x`–`2.0x`, `N`/`P` Next/Prev, `O` Open).
- 🔄 **Local Media Converter**: Convert local video/audio files to MP3, M4A, FLAC, WAV, or compressed MP4 directly inside PlayGrab using bundled FFmpeg.
- 🚀 **Mandatory Release Auto-Updater & Desktop Integration**: Checks GitHub Releases on startup, plus optional clipboard link monitoring, minimize to system tray, and Windows notifications.
- 🌐 **Platform Auto-Detector & Optional Proxy**: Dynamic platform badges and optional HTTP/SOCKS5 proxy configuration in **Settings**.
- ⚡ **Live Download Queue**: Configurable concurrency (`1`–`5`), real-time progress percentage, speed, ETA, size counter, pause/resume, and retry support.
- 📜 **Searchable History**: Track, filter, open folder, and launch past media files.
- 🌙 **Modern Dark UI**: CustomTkinter interface designed for Windows.

---

## 🚀 Quick Start Guide

1. Download **`PlayGrab-v1.4.1-Setup.exe`** (or portable `.exe`) from [Releases](../../releases/latest).
2. Launch the application.
3. Paste any video, playlist, short, or Pinterest pin link into the input field (or click **📋 Batch**).
4. Click **Fetch Media** $\rightarrow$ Choose your resolution/format (and optional clip range).
5. Click **Download**.
6. Once downloaded, click **▶ Play Media** to watch directly inside PlayGrab!

---

## 🔧 Supported URL Examples

```text
https://www.youtube.com/watch?v=VIDEO_ID          → YouTube Video
https://www.youtube.com/shorts/SHORT_ID            → YouTube Short
https://www.youtube.com/playlist?list=PLAYLIST_ID  → Full Playlist
https://www.tiktok.com/@user/video/ID              → TikTok Video
https://www.instagram.com/reel/REEL_ID/            → Instagram Reel
https://www.pinterest.com/pin/PIN_ID/              → Pinterest Video / Image Pin
https://x.com/user/status/STATUS_ID                → Twitter / X Video
```

---

## 📄 License & Credits

- Created by **w4simg**
- Powered by `yt-dlp`, `CustomTkinter`, `Python-VLC`, `FFmpeg`, `pystray`, and `PyInstaller`.
