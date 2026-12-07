# 🎬 PlayGrab v1.4.0

**Universal Media Downloader & Built-in Player for Windows**

PlayGrab is a fast, modern desktop application that lets you download and play videos, shorts, playlists, images, and audio from YouTube, TikTok, Instagram, Pinterest, Dailymotion, Twitter/X, Facebook, Twitch, and 1000+ supported sites — all with a single click.

![Version](https://img.shields.io/badge/Version-v1.4.0-blue?style=for-the-badge&logo=github)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows)
![Media Player](https://img.shields.io/badge/Player-Built--in%20VLC-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-Free-green?style=for-the-badge)

---

## 📥 Download PlayGrab

Choose your preferred format from [GitHub Releases](../../releases/latest):

| Download Link | Description | Recommended For |
|---|---|---|
| ⚡ **[Download PlayGrab Setup Wizard (`PlayGrab-v1.4.0-Setup.exe`)](../../releases/latest)** | Full Windows Installer with Start Menu & Desktop shortcuts | **Most Users** (Easy Install) |
| 🧰 **[Download Portable Executable (`PlayGrab-v1.4.0-Windows-x64.exe`)](../../releases/latest)** | Standalone executable — no setup required | USB drives / Portable |

> **Note**: FFmpeg is pre-bundled into the executable. Embedded playback uses VLC if installed on Windows, with automatic fallback to your default system media player.

---

## ✨ Features

- 🎥 **Universal Site Downloader**: High-speed downloads for YouTube, YouTube Shorts, Playlists, TikTok, Instagram Reels, Pinterest (videos, `pin.it` links, and photo/GIF pins), Dailymotion, Twitter/X, Facebook, Twitch clips, Reddit, SoundCloud, Bandcamp, and 1000+ `yt-dlp` supported sites.
- 🎬 **Built-in Media Player with Keyboard Controls**: Watch downloaded videos or listen to music directly inside the app with mouse & keyboard controls (`Space`/`K` Play-Pause, `←`/`→` ±5s, `J`/`L` ±10s, `↑`/`↓` Volume, `M` Mute, `S` Stop, `[`/`]` Speed `0.5x`–`2.0x`, `O` Open File) or open in your default player.
- 🚀 **Mandatory Release Auto-Updater**: Checks GitHub Releases on startup and downloads the latest version directly so you always stay up to date.
- 🌐 **Platform Auto-Detector & Optional Proxy**: Automatically identifies pasted links (`YouTube`, `TikTok`, `Instagram`, `Pinterest`, `Dailymotion`, `Twitter/X`, etc.) and supports optional HTTP/SOCKS5 proxy settings in **Settings**.
- 🎚️ **Multi-Resolution & Codec Selector**: Choose between 4K (2160p), 1080p Full HD, 720p HD, 480p, 360p, or high-quality audio codecs (MP3 320kbps, M4A, FLAC, WAV).
- ⚡ **Live Download Queue**: Concurrent download pool with real-time progress percentage, download speed, ETA, size counter, pause/resume, and retry support.
- 📜 **Searchable History**: Track, filter, open folder, and launch past media files.
- 🌙 **Modern Dark UI**: CustomTkinter interface designed for Windows.

---

## 🚀 Quick Start Guide

1. Download **`PlayGrab-v1.4.0-Setup.exe`** (or portable `.exe`) from [Releases](../../releases/latest).
2. Launch the application.
3. Paste any video, playlist, short, or Pinterest pin link into the input field.
4. Click **Fetch Media** $\rightarrow$ Choose your preferred resolution or format.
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
- Powered by `yt-dlp`, `CustomTkinter`, `Python-VLC`, `FFmpeg`, and `PyInstaller`.
