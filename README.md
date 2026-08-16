# 🎬 PlayGrab v1.2.0

**Universal Media Downloader & Built-in Player for Windows**

PlayGrab is a fast, modern desktop application that lets you download and play videos, shorts, playlists, and audio from YouTube, TikTok, Instagram, Twitter/X, Facebook, Twitch, and 1000+ supported sites — all with a single click.

![Version](https://img.shields.io/badge/Version-v1.2.0-blue?style=for-the-badge&logo=github)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows)
![Media Player](https://img.shields.io/badge/Player-Built--in%20VLC-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-Free-green?style=for-the-badge)

---

## 📥 Download PlayGrab

Choose your preferred format from [GitHub Releases](../../releases/latest):

| Download Link | Description | Recommended For |
|---|---|---|
| ⚡ **[Download PlayGrab Setup Wizard (`PlayGrab-v1.2.0-Setup.exe`)](../../releases/latest)** | Full Windows Installer with Start Menu & Desktop shortcuts | **Most Users** (Easy Install) |
| 🧰 **[Download Portable Executable (`PlayGrab-v1.2.0-Windows-x64.exe`)](../../releases/latest)** | Standalone executable — no setup required | USB drives / Portable |

> **Note**: No Python or external dependencies required. FFmpeg is pre-bundled into the executable.

---

## ✨ Features

- 🎥 **Universal Site Downloader**: High-speed downloads for YouTube, YouTube Shorts, Playlists, TikTok, Instagram Reels, Twitter/X, Facebook, Twitch clips, Reddit, SoundCloud, and 1000+ sites.
- 🎬 **Built-in VLC Media Player**: Watch downloaded videos or listen to music directly inside the app with full controls (Seek bar, Volume, Speed 0.5x–2.0x, Play/Pause, Stop).
- 🧩 **1-Click Engine Auto-Updater**: Update the underlying extraction engine (`yt-dlp`) in 1 click directly inside Settings so downloads never break when platforms update.
- 🌐 **Platform Auto-Detector**: Automatically identifies pasted links and displays dynamic platform badges (`YouTube`, `TikTok`, `Instagram`, `Twitter/X`, etc.).
- 🎚️ **Multi-Resolution & Codec Selector**: Choose between 4K (2160p), 1080p Full HD, 720p HD, 480p, 360p, or high-quality audio codecs (MP3 320kbps, M4A, FLAC, WAV).
- ⚡ **Live Download Queues**: Real-time progress percentage, download speed (`MB/s`), estimated time remaining (`ETA`), and size counter.
- 📜 **Searchable History**: Easily track, search, and launch past media files.
- 🌙 **Modern Dark UI**: Fluid CustomTkinter user interface designed for Windows.

---

## 🚀 Quick Start Guide

1. Download **`PlayGrab-v1.2.0-Setup.exe`** (or portable `.exe`) from [Releases](../../releases/latest).
2. Launch the application.
3. Paste any video, playlist, or short link into the input field.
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
https://x.com/user/status/STATUS_ID                → Twitter / X Video
```



---

## 📄 License & Credits

- Created with ❤️ by **unix boi**
- Powered by `yt-dlp`, `CustomTkinter`, `Python-VLC`, `FFmpeg`, and `PyInstaller`.
