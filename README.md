# 🎬 playgrab (Android)

**Universal Media Downloader, FFmpeg Converter & Built-in Player for Android**

`playgrab` is a native Android application that lets you download, trim, convert, and play videos, shorts, playlists, clips, images, and audio from YouTube, TikTok, Instagram, Pinterest, Twitter/X, Facebook, Twitch, and 1000+ supported sites — right on your phone.

![Version](https://img.shields.io/badge/Version-v1.4.2-blue?style=for-the-badge&logo=github)
![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Player](https://img.shields.io/badge/Player-Media3%20ExoPlayer-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

> [!WARNING]
> ### ⚠️ Important Disclaimer, Account Risk & No-Update Notice
>
> - **Use At Your Own Risk:** You are solely responsible for everything you download and how you use `playgrab`. Respect copyright laws and each platform's Terms of Service. If anything happens as a result of using this application, **you accept full responsibility and all consequences**.
> - **Account / Sign-In Warning:** Signing in or importing cookies (`Sign In` / `cookies.txt`) for platforms like **Instagram**, **YouTube**, or others sends requests using your session. Heavy or automated downloading can trigger rate limits, verification checkpoints, temporary locks, or **account suspension**. **Never use your primary/personal account** — use a disposable/secondary account if you choose to sign in, at your own risk.
> - **No Ongoing Update Guarantee:** This app and repository are provided **"AS IS"** with **no promise or schedule of future updates, fixes, or maintenance**. If third-party websites change their APIs or stop working, we are not obligated to release updates (you can try **Settings → Update yt-dlp** in-app for extractor updates, but continued compatibility is not guaranteed).

---

## 📥 Download APK (Which APK Should I Install?)

Choose the APK matching your device architecture from [GitHub Releases](../../releases/latest):

| APK File | Target Architecture | Recommended For |
|---|---|---|
| ⚡ **`playgrab-v1.4.2-arm64-v8a-release.apk`** (`54.84 MB`) | 64-bit ARM (`arm64-v8a`) | **Most Users** — nearly all modern Android phones (Xiaomi, Samsung, Pixel, OnePlus, Realme, Vivo, etc.) |
| 📱 **`playgrab-v1.4.2-armeabi-v7a-release.apk`** (`48.50 MB`) | 32-bit ARM (`armeabi-v7a`) | Older or entry-level 32-bit Android devices |
| 💻 **`playgrab-v1.4.2-x86_64-release.apk`** (`57.69 MB`) | 64-bit x86 (`x86_64`) | Android Studio emulators, Chromebooks, and x86 tablets |

> **Note**: If you see *"App not installed"* or a conflict with an older build, uninstall the previous version first and install `playgrab-v1.4.2-arm64-v8a-release.apk`.

---

## ✅ What Can & Cannot Be Downloaded

### ✅ Works Without Signing In
- **YouTube, YouTube Shorts & Playlists**: Public videos and audio streams *(some IP addresses or age-restricted videos may still trigger YouTube bot checks)*.
- **Pinterest**: Video pins, `pin.it` short links, and high-resolution photo/GIF pins.
- **Public Video/Audio Platforms**: TikTok *(requires VPN or Proxy in Settings if blocked in your region)*, Facebook (public), Twitter/X, Reddit, Twitch, Dailymotion, Vimeo, SoundCloud, Bilibili, Bandcamp, and most public `yt-dlp` supported sites.
- **Public Instagram Posts & Reels**: Works when Instagram does not enforce an IP rate-limit or login wall on the requested link.

### 🔐 Works Only With Your Own Sign-In (`Sign In` / `cookies.txt`)
- **Instagram Stories & Highlights** (`instagram.com/stories/...` and `/stories/highlights/...`) — **videos only**; Instagram blocks all unauthenticated requests to Stories and Highlights even on public accounts.
- **Login-gated or rate-limited Instagram Reels**, **age-restricted YouTube videos**, and **content visible to your account**.

### ❌ Cannot Be Downloaded
- **DRM-Protected Paid Streaming Services**: Netflix, Amazon Prime Video, Disney+, Hotstar, Spotify DRM streams, etc.
- **Photo-Only Instagram Posts, Carousels & Image Stories/Highlights**: `yt-dlp` only extracts video streams on Instagram; image-only Instagram items are skipped.
- **Private Content** your account does not have permission to view.
- **Strict Anti-Bot / Cloudflare / Turnstile-Protected Sites**, or platforms whose web APIs have recently changed until `yt-dlp` supports them.

---

## ✨ Features

- 🎥 **Universal Site Downloader**: Powered by `yt-dlp` + QuickJS runtime + bundled FFmpeg for 1000+ supported sites.
- 📲 **Android Share Sheet & Clipboard Monitor**: Share links directly from YouTube, TikTok, Instagram, or your browser into `playgrab`, or enable clipboard link detection.
- 🔐 **Built-in Browser Sign-In (`cookies.txt`)**: Optional in-app sign-in or `.txt` cookie import for login-gated content.
- 📋 **Batch Multi-URLs, Playlists & Clip Trimming**: Paste multiple URLs or import a `.txt` list, pick individual playlist items, and optionally trim downloads by `From` / `To` timestamps (`SS`, `MM:SS`, `HH:MM:SS`).
- 🎚️ **Dynamic Quality & Size Inspector**: Displays real available video resolutions with estimated file sizes, plus audio codecs (`MP3`, `M4A`, `FLAC`, `WAV`), custom filename templates, and SponsorBlock sponsor removal.
- 📂 **Custom Save Folder Picker**: Choose any folder on internal storage or SD card, or use the default `Downloads/playgrab` folder.
- 🎬 **Built-in Media3 ExoPlayer**: Video & audio playback, playlist/folder queue (`Prev`/`Next`, `Loop`, `Shuffle`), embedded audio cover art, sidecar `.srt`/`.vtt` subtitles, playback speed (`0.5x`–`2.0x`), double-tap `±10s` seek, landscape fullscreen mode, and external player launch.
- 🔄 **Local Media Converter (Bundled FFmpeg)**: Convert local video/audio files to MP3 (320kbps), M4A (AAC), FLAC (Lossless), WAV, MP4 (H.264), or Compressed 720p MP4 directly on-device.
- 📜 **Searchable History & Adaptive UI**: Smooth opening animation, Dark/Light/System themes with selectable accent colors, and responsive layouts for phones, foldables, and tablets.

---

## 🚀 Quick Start

1. Download **`playgrab-v1.4.2-arm64-v8a-release.apk`** from [Releases](../../releases/latest) and install it on your Android device.
2. Open **playgrab** and grant notification/storage access when prompted.
3. Paste any video, playlist, short, or Pinterest pin link (or share directly from another app to **playgrab**).
4. Tap **Fetch Media** $\rightarrow$ choose Video/Music, quality/codec, and optional clip trim range.
5. Tap **Download**, then play directly inside **playgrab**!

---

## 📄 License & Credits

- Created by **w4simg**
- Licensed under the [MIT License](LICENSE) — provided **AS IS**, without warranty of any kind.
- Powered by `yt-dlp`, `FFmpeg`, `AndroidX Media3 (ExoPlayer)`, `Jetpack Compose`, `OkHttp`, and `Coil`.
