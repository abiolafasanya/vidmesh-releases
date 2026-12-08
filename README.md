# Vidmesh

**One video in. Every platform out.**

Vidmesh is a desktop app for editing a video, writing its titles and descriptions, designing a thumbnail, and publishing it to YouTube. Everything runs on your computer: there is no server, account or subscription to set up.

This repository only hosts the **downloads**. Pick the latest version on the [Releases page](../../releases/latest).

## Download

| System | File to download |
| --- | --- |
| Windows 10/11 | `Vidmesh-…-win-x64.exe` (installer) |
| macOS, Apple Silicon (M1 and later) | `Vidmesh-…-mac-arm64.dmg` |
| macOS, Intel | `Vidmesh-…-mac-x64.dmg` |
| Linux | `Vidmesh-…AppImage` (any distro) or `Vidmesh-….deb` (Debian/Ubuntu) |

The installers are about 230 MB because they include ffmpeg and yt-dlp. There is nothing else to install.

### First launch

The builds are not code-signed yet, so your system will warn you the first time:

- **Windows:** SmartScreen says "Windows protected your PC". Click **More info → Run anyway**.
- **macOS:** right-click the app and choose **Open**, then **Open** again.
- **Linux AppImage:** make it executable first: `chmod +x Vidmesh-*.AppImage`, then run it.

On first launch Vidmesh asks you to **choose a passcode**. You enter it every time the app starts, and after **File → Lock**.

## What you can do

- Upload videos up to 10 GB, or import from a link (direct links work out of the box).
- Cut by selecting on the timeline, or by deleting words in the transcript.
- Remove silences and filler words, split into clips, crop to 16:9, 9:16, 1:1 or 4:5.
- Export the edited video as **MP4**, the audio as **MP3** (128–320 kbps), or captions as **SRT**.
- Generate titles, descriptions, tags and chapters with Claude, ChatGPT, DeepSeek or Gemini.
- Design a thumbnail from a frame, then publish or schedule to YouTube.

## Setup for the optional features

Editing, cutting and exports work straight away. Transcription, AI writing and YouTube need your own keys. Open **File → Open settings file…**, add the lines you need, save, then **File → Restart Vidmesh**.

```ini
# Transcription (any OpenAI-compatible endpoint with word timestamps)
TRANSCRIBE_BASE_URL=https://api.openai.com/v1
TRANSCRIBE_API_KEY=...

# AI titles and descriptions (one or more)
ANTHROPIC_API_KEY=...

# YouTube: an OAuth client of type "Desktop app" with the YouTube Data API v3 enabled
YOUTUBE_CLIENT_ID=...
YOUTUBE_CLIENT_SECRET=...

# Optional: set the passcode here instead of in the app
# VIDMESH_PASSCODE=...
```

Connecting YouTube opens Google's sign-in in your normal browser and returns to the app.

## Your data

Your projects, videos and settings stay on your computer, in one folder (**File → Open data folder**):

| System | Location |
| --- | --- |
| Windows | `%APPDATA%\vidmesh-desktop\data` |
| macOS | `~/Library/Application Support/vidmesh-desktop/data` |
| Linux | `~/.config/vidmesh-desktop/data` |

Back up that folder to back up everything. To move to another computer, close Vidmesh and copy it across. Vidmesh only talks to the internet for the services you set up above (transcription, AI, YouTube).

## Updates

The Windows installer and the Linux AppImage check this page on launch and every 6 hours, download new versions in the background, and offer to restart. **Help → Check for updates…** checks right away. On macOS and with the `.deb`, download the new version from the Releases page and install it over the old one; your data is kept.

Versions with a suffix such as `-beta.1` are pre-releases. Only people already on a pre-release get those automatically.

## Help

Something not working? **File → Show server log** shows what the app was doing. Please attach it when you open an issue here.
