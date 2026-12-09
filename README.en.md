<p align="center">
  <img src="images/hero.png" alt="Download VOID Premium" width="100%">
</p>

<p align="center">
  <a href="README.md">🇹🇷 Türkçe</a> ·
  <a href="https://github.com/Hawknq"><b>Profile</b></a> ·
  <a href="https://hawkingunion.space">Bots</a> ·
  <a href="https://discord.gg/hawkingunion">Discord</a>
</p>

<p align="center">
  <b>Kick clip &amp; VOD downloader</b> · Windows desktop app<br>
  Quality choice, 4K 60 fps upscaling, vertical output for TikTok / Shorts, persistent download queue.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows-0b0f16?style=for-the-badge&logo=windows&logoColor=white">
  <img alt="Version" src="https://img.shields.io/badge/version-1.19.0-f33b46?style=for-the-badge">
  <img alt="ffmpeg" src="https://img.shields.io/badge/ffmpeg-included-0b0f16?style=for-the-badge&logo=ffmpeg&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/license-all_rights_reserved-f33b46?style=for-the-badge">
</p>

<p align="center">
  <a href="VOID-Premium-Setup.zip"><img src="images/cta.png" alt="Download VOID Premium" width="420"></a><br>
  <sub><a href="CHANGELOG.md">Release notes</a> · <a href="https://github.com/Hawknq/VOID-Premium---Hawking-Limited-Edition/releases/latest">Latest release</a></sub>
</p>

---

| Home | Channel browser |
| --- | --- |
| ![Home](images/en-01-home.png) | ![Channel browser](images/en-02-channels.png) |

| Quality, vertical format and crop preview | YouTube playlist |
| --- | --- |
| ![Quality and vertical format](images/en-03-quality-vertical.png) | ![YouTube playlist](images/en-06-youtube.png) |

| Download history | Settings |
| --- | --- |
| ![Download history](images/en-07-history.png) | ![Settings](images/en-04-settings.png) |

> The interface is available in Turkish and English (chosen in the installer, or in Settings > Language). Screenshots show the English interface; titles and thumbnails are sample data.

## Features

### ⬇️ Downloading
- **Clips and VODs:** paste a Kick link (or several at once) or open a channel and pick what you want.
- **Quality choice:** every source quality (1080p60, 720p60, 480p…), sorted low to high, each with an **estimated size**.
- **4K 60 / 2K 60 / 1080p60 upscaling:** output higher than what Kick offers (no real detail is added, and the app says so).
- **Section trimming:** download only the range you want; set start/end from the preview, save a frame as PNG.
- **Short video (TikTok · YouTube Shorts · Reels):** 1080×1920 or 720×1280 vertical output with *blurred background* or *crop* (you pick left, center or right). Save the range as a **GIF** too.
- **Watch in the app:** preview clips and VODs before downloading.

### ▶️ YouTube
- **Video or audio only:** 144p to 4K with estimated size. Required tools are downloaded on first use.
- **Subtitles:** download as `.srt` or embed in the MP4.
- **Playlists:** paste a playlist link, pick videos; they download in order and a failure does not stop the rest.

### 📋 Queue and automation
- **Persistent queue:** 1–8 parallel downloads, priority, pause/cancel/retry, speed limit; resumes after a restart.
- **Scheduled start:** start the queue at a set time (e.g. 03:00).
- **Channel following:** get a notification when a followed Kick channel posts a new clip.
- **Queue export / import:** save pending downloads to a file and load them later or on another PC.
- **After the queue:** optionally close the app, sleep or shut down the computer (one time, with a 30-second warning).
- **Channel folders:** optionally save Kick downloads into a subfolder per channel.
- **Clipboard detection and drag-and-drop**, **background mode** (tray, start with Windows, notifications, taskbar progress).

### 🔎 Channel browser and history
- **Channel browser:** date, duration, views and "top N" filters, bulk select, "download all clips".
- **History:** separate Kick / YouTube filters, search, show in folder, **play with one click**, download again, auto-clean.

### 🎨 Interface
- **Turkish / English**, **day / night mode** (button or Ctrl+T, follows Windows if you choose "System"), a **splash screen**, text size setting.

### 🆘 Help
- A first-run tour, a keyboard shortcut list (press `?`) and a one-click **Report on GitHub** button that pre-fills an issue with your error report.

### 🔄 Install and update
- **In-app updates** with a **"What's new"** window and one-click install.
- ffmpeg is bundled; nothing else to install.

## Install

1. Download [VOID-Premium-Setup.zip](VOID-Premium-Setup.zip) and extract it.
2. Run `VOID-Premium-Setup-x.y.z.exe`, choose your language and follow the wizard (no admin rights needed).
3. If Windows SmartScreen warns you, click **More info → Run anyway**. The app is not code-signed yet, so Windows does not recognize the publisher.
4. Open **VOID Premium** from the desktop shortcut.

**Updating:** run the new installer over the old one, or use "Update now" inside the app. Settings and history are kept.

## Notes

- Only download your own content or content you have permission to download; complying with copyright and Kick's terms is your responsibility.
- VOID Premium is not affiliated with or endorsed by Kick.

## Third-party components

The installer bundles these open source components, each under its own license (the VOID license does not cover them): [Electron](https://www.electronjs.org/) (MIT), [ffmpeg](https://ffmpeg.org/) binary via [ffmpeg-static](https://github.com/eugeneware/ffmpeg-static) (GPL-3.0-or-later; source at ffmpeg.org), [hls.js](https://github.com/video-dev/hls.js) (Apache-2.0).

## License

VOID Premium is **not open source**. It is free for personal use; republishing, modifying, selling or redistributing under another name is prohibited.

- [LICENSE](LICENSE) · [EULA.txt](EULA.txt) · [TRADEMARK.md](TRADEMARK.md) · [PRIVACY.md](PRIVACY.md)

> Versions 1.12.0 and earlier were released under the MIT license. Versions 1.13.0 and later are covered by the license above.

---

<p align="center">
  <b>VOID™ Premium</b> · © 2026 Tunahan Asma (Hawking) · All rights reserved<br>
  <a href="https://hawkingunion.space">hawkingunion.space</a>
</p>
