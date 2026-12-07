# 🎬 playgrab (Android)

**Universal Media Downloader, FFmpeg Converter & Built-in Player for Android**

`playgrab` is a native Android application that lets you download, trim, convert, and play videos, shorts, playlists, clips, images, and audio from YouTube, TikTok, Instagram, Pinterest, Twitter/X, Facebook, Twitch, and 1000+ supported sites — right on your phone.

![Version](https://img.shields.io/badge/Version-v1.4.1-blue?style=for-the-badge&logo=github)
![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Player](https://img.shields.io/badge/Player-Media3%20ExoPlayer-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 📥 Download APK (Which APK Should I Install?)

Choose the APK matching your device architecture from [GitHub Releases](../../releases/latest):

| APK File | Target Architecture | Recommended For |
|---|---|---|
| ⚡ **`playgrab-v1.4.1-arm64-v8a-release.apk`** (~54.8 MB) | 64-bit ARM (`arm64-v8a`) | **Most Users** — nearly all modern Android phones (Xiaomi, Samsung, Pixel, OnePlus, Realme, Vivo, etc.) |
| 📱 **`playgrab-v1.4.1-armeabi-v7a-release.apk`** (~48.5 MB) | 32-bit ARM (`armeabi-v7a`) | Older or entry-level 32-bit Android devices |
| 💻 **`playgrab-v1.4.1-x86_64-release.apk`** (~57.7 MB) | 64-bit x86 (`x86_64`) | Android Studio emulators, Chromebooks, and x86 tablets |

> **Note**: If you see *"App not installed"* or a conflict with an older build, uninstall the previous version first and install `playgrab-v1.4.1-arm64-v8a-release.apk`.

---

## ✨ Features

- 🎥 **Universal Site Downloader**: Downloads from YouTube, YouTube Shorts, Playlists, TikTok, Instagram, Pinterest (videos, `pin.it` short links, and high-res photo/GIF pins), Dailymotion, Twitter/X, Facebook, Twitch, Reddit, SoundCloud, and 1000+ `yt-dlp` supported sites.
- 📲 **Android Share Sheet & Clipboard Monitor**: Share links directly from YouTube, TikTok, Instagram, or your browser into `playgrab`, or enable clipboard link detection.
- 📋 **Batch Multi-URLs, Playlists & Clip Trimming**: Paste multiple URLs or import a `.txt` list, pick individual playlist items, and optionally trim downloads by `From` / `To` timestamps (`SS`, `MM:SS`, `HH:MM:SS`).
- 🎚️ **Dynamic Quality & Size Inspector**: Displays real available video resolutions with estimated file sizes, plus audio codecs (`MP3`, `M4A`, `FLAC`, `WAV`), custom filename templates, SponsorBlock sponsor removal, and `cookies.txt` import for login-gated sites.
- 📂 **Custom Save Folder Picker**: Choose any folder on internal storage or SD card, or use the default `Downloads/playgrab` folder.
- 🎬 **Built-in Media3 ExoPlayer**: Video & audio playback, playlist/folder queue (`Prev`/`Next`, `Loop`, `Shuffle`), embedded audio cover art, sidecar `.srt`/`.vtt` subtitles, playback speed (`0.5x`–`2.0x`), double-tap `±10s` seek, landscape fullscreen mode, and external player launch.
- 🔄 **Local Media Converter (Bundled FFmpeg)**: Convert local video/audio files to MP3 (320kbps), M4A (AAC), FLAC (Lossless), WAV, MP4 (H.264), or Compressed 720p MP4 directly on-device.
- 🚀 **Mandatory Release Auto-Updater & In-App `yt-dlp` Updater**: Checks GitHub Releases on launch to keep the app up to date, plus one-tap `yt-dlp` engine updates in Settings.
- 📜 **Searchable History & Adaptive UI**: Smooth opening animation, Dark/Light/System themes with selectable accent colors, and responsive layouts for phones, foldables, and tablets.

---

## 🚀 Quick Start

1. Download **`playgrab-v1.4.1-arm64-v8a-release.apk`** from [Releases](../../releases/latest) and install it on your Android device.
2. Open **playgrab** and grant notification/storage access when prompted.
3. Paste any video, playlist, short, or Pinterest pin link (or share directly from another app to **playgrab**).
4. Tap **Fetch Media** $\rightarrow$ choose Video/Music, quality/codec, and optional clip trim range.
5. Tap **Download**, then play directly inside **playgrab**!

---

## 📄 License & Credits

- Created by **w4simg**
- Licensed under the [MIT License](LICENSE)
- Powered by `yt-dlp`, `FFmpeg`, `AndroidX Media3 (ExoPlayer)`, `Jetpack Compose`, `OkHttp`, and `Coil`.
