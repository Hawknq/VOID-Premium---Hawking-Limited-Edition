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
  <img alt="Version" src="https://img.shields.io/badge/version-2.4.1-f33b46?style=for-the-badge">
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

| Editor | Library and statistics |
| --- | --- |
| ![Editor](images/en-09-editor.png) | ![Library](images/en-10-library.png) |

| Automation |
| --- |
| ![Automation](images/en-11-automation.png) |

| Download Center (files + torrents) |
| --- |
| ![Download Center](images/en-12-download-center.png) |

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

### ✂️ Editor
- **Cut, join, speed up:** pick segments from a video you downloaded or have locally, reorder and join them; speed 0.25×–4×.
- **Audio:** raise/lower the volume or normalize it.
- **Vertical template:** game on top, camera below for TikTok / Shorts / Reels; pick the camera area with a frame on the preview.
- **Logo, intro and outro:** add a corner logo; add a video or image at the start/end.
- **Kick chat:** burn the stream's chat into the video; find the **most active moments** by chat density and add them as segments.
- **Automatic subtitles:** generate `.srt` with offline speech recognition and optionally burn them in.

### 📥 Download Center
- **Accelerated file downloads:** Any `http/https` link downloads with 1–16 parallel connections per file; interrupted downloads resume, with a speed limit and checksum (SHA-256 / SHA-1 / MD5) verification. Files are sorted into folders by type (Video, Music, Documents…).
- **Torrent and magnet:** Paste a `magnet:` link or choose a `.torrent` file; pick which files to download before it starts. Sharing after the download (by time or ratio) is optional, and download/upload speed limits are available.
- **Pause / resume / cancel**, live speed, peer and connection counts; in its own tab, separate from the Kick and YouTube queue.
- **Drag and drop** (links, magnets, `.torrent`), total speed indicator and **Pause all / Resume all**.
- **uTP + TCP torrents**, file priority (★), sequential download and a **Watch** button for the video being downloaded.
- **Stream playlists (m3u8):** A `.m3u8` address is saved as a single MP4 (DRM-protected streams are not downloaded).
- **RSS feeds:** Lists new items and can download the ones matching your filter automatically.
- **Internet Archive search:** Search the archive and download via torrent.

### 🧩 Browser extension — VOID ile indir

<img src="images/13-eklenti.png" alt="VOID ile indir extension popup" width="320">

For Chrome, Opera and Brave: hands downloads over to the app, adds a **download** button on page videos and a right-click menu. The extension's own interface is in Turkish.

<img src="images/en-14-extension-tab.png" alt="Extension tab in the app" width="720">

The extension ships inside the app; there is nothing else to download.

1. Choose **Download Center → Download extension**. The files are saved to **Documents\VOID ile indir**, the connection is turned on and the **Extension** tab opens.
2. Open your browser's extensions page (the tab copies the address), enable **Developer mode**, click **Load unpacked** and select that folder.
3. Paste the **pairing code** from the tab into the extension popup. The tab shows when it is connected.

When the app updates, the files in that folder are refreshed too; just press **reload** on the extensions page.

The connection works on your own computer only (127.0.0.1), is off by default and rejects requests without the code.

### 🧰 Other VOID extensions
The **Extension** tab also downloads **VOID Quality**, **VOID Deals** and **VOID Capture** in one click. Files go to **Documents\VOID Eklentiler**; add each once with "Load unpacked". Their own interfaces are in Turkish.

### 🧰 Download engine
- **Output formats:** MP4, WebM, MP3, M4A.
- **Target size:** Discord (10/25/50 MB), WhatsApp (16 MB), X (512 MB) or your own limit; the file is fitted under it.
- **Hardware acceleration:** use an NVIDIA, AMD or Intel card; falls back to the processor automatically on problems.
- **Resume interrupted downloads:** direct-file downloads continue where they stopped.
- **Live stream recording:** record a live Kick stream and stop whenever you like; the recording is kept.

### 📚 Library
- **Favorites, tags, collections** and a gallery view.
- **Statistics and disk:** last 14 days, most downloaded channels, disk usage.
- **Cleanup suggestion** (sends to the recycle bin, never touches favorites) and a **duplicate finder**.
- Warns when you select content you already downloaded.

### 🤖 Automation
- **Rules:** new clips on a channel that match views, length and word conditions are downloaded automatically.
- **Scheduled batch download:** a channel's newest clips are downloaded at the times and days you choose.
- **Folder watch:** Kick links in `.txt` / `.url` / `.md` files dropped into a folder are added to the queue.

### 🛠️ System
- **Proxy** support, a **diagnostics bundle** (ZIP without personal data), **mini mode** (Ctrl+M), a portable-build script and an optional **Discord status**.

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
- With torrents your IP address is visible to other peers (the proxy setting does not apply to torrent peers); use a VPN if you want privacy. The torrent engine uses uTP, TCP, DHT and trackers; browser-only WebRTC peers are not supported.
- VOID Premium is not affiliated with or endorsed by Kick.

## Third-party components

The installer bundles these open source components, each under its own license (the VOID license does not cover them): [Electron](https://www.electronjs.org/) (MIT), [ffmpeg](https://ffmpeg.org/) binary via [ffmpeg-static](https://github.com/eugeneware/ffmpeg-static) (GPL-3.0-or-later; source at ffmpeg.org), [hls.js](https://github.com/video-dev/hls.js) (Apache-2.0), [WebTorrent](https://github.com/webtorrent/webtorrent) and its dependencies (mostly MIT; torrent engine).

The VOID Capture extension also includes [gifenc](https://github.com/mattdesl/gifenc) (MIT).

## License

VOID Premium is **not open source**. It is free for personal use; republishing, modifying, selling or redistributing under another name is prohibited.

- [LICENSE](LICENSE) · [EULA.txt](EULA.txt) · [TRADEMARK.md](TRADEMARK.md) · [PRIVACY.md](PRIVACY.md)

> Versions 1.12.0 and earlier were released under the MIT license. Versions 1.13.0 and later are covered by the license above.

---

<p align="center">
  <b>VOID™ Premium</b> · © 2026 Tunahan Asma (Hawking) · All rights reserved<br>
  <a href="https://hawkingunion.space">hawkingunion.space</a>
</p>
