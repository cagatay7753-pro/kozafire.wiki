# 🔥 Welcome to the KozaFire Wiki!

**KozaFire** is a free, open-source, and ad-free desktop application for Windows designed to download 8K UHD videos and lossless audio with zero clutter.

---

## 📚 Quick Navigation

- **Installation:** Download the latest `.msi` installer from the [Releases](https://github.com/cagatay7753-pro/kozafire/releases) page and double-click to install.
- **Usage:** Copy any YouTube, Shorts, or playlist URL, press `Ctrl+V` (or drag & drop into the window), choose your mode, and click **Download**.
- **Default Save Paths:**
  - Videos: `Videos > KozaFire`
  - Music / Audio: `Music > KozaFire`
  *(Both paths can be customized anytime from the main screen or settings.)*

---

## 🎛️ Download Modes & Formats

| Mode | Supported Formats | Key Features |
| :--- | :--- | :--- |
| **Video** | `MP4` (recommended), `MKV` (8K lossless), `WEBM` | Lossless FFmpeg merging, up to 8K UHD, optional subtitle toggle. |
| **Audio / Music** | `MP3 (320k)`, `FLAC`, `M4A`, `OPUS`, `WAV` | Automatically embeds album cover art and artist metadata. |
| **Both at Once** | Video + Separate Audio | Saves both the full video and an extracted audio file in one click. |

---

## ❓ Frequently Asked Questions (FAQ)

### Windows SmartScreen says "Windows protected your PC". Is it safe?
Yes. Because KozaFire is an independent open-source project, the `.msi` installer is not yet signed with a paid commercial certificate. You can click **More info → Run anyway**, or verify the latest installer's SHA-256 hash and VirusTotal report on the [Releases](https://github.com/cagatay7753-pro/kozafire/releases) page.

### Why does MP4 sometimes not support 8K?
YouTube serves 8K streams primarily in VP9/AV1 codecs. For maximum compatibility across phones, Windows Media Player, and video editors, use **MP4**. For true **8K lossless** archiving, select **MKV**.

### Where do my downloaded files go?
By default, videos are saved to `Videos\KozaFire` and audio files to `Music\KozaFire`. You can change the output folder directly below the download options.

### How do I report a bug or request a feature?
Open a new ticket on the [Issues](https://github.com/cagatay7753-pro/kozafire/issues) tab with a brief description (and a screenshot if possible).