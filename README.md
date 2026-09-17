# SelfShorts

[English](README.md) | [简体中文](README.zh-CN.md)

A TikTok-style full-screen vertical feed player for local videos, images, and audio files. Built with vanilla HTML, CSS, and JavaScript — no frameworks, no build tools.

## Features

- **Vertical Feed** — Scrollable full-screen slides with snap scrolling
- **Video / Image / Audio Support** — Place any media in the `media/` directory
- **Play/Pause** — Double-click video or press `Space`
- **2x Speed** — Long-press (400ms) on video/audio to fast-forward
- **Clean Mode** — Single-click to hide all UI, only media remains
- **Seek Bar** — Drag to seek, auto-hides with controls
- **Like & Comment** — Sidebar interactions with animations
- **Mute Toggle** — Press `M` or click the mute button
- **Unmute on First Click** — Click anywhere to unmute on first visit (browser autoplay policy)
- **Keyboard Shortcuts** — `↑↓` navigation, `←→` seek, `R` shuffle
- **Language Switch** — `EN / 中文` button, `?lang=` parameter, browser auto-detect, English fallback
- **Responsive** — Adapts to mobile and desktop

## Quick Start

```bash
# 1. Place media files into the media/ directory
# 2. Start the server
npm start
# 3. Open http://localhost:8080
```

### Supported Formats

| Type  | Extensions                         |
| ----- | ---------------------------------- |
| Video | mp4, webm, mov                     |
| Image | jpg, jpeg, png, gif, webp, bmp     |
| Audio | mp3, wav, flac, aac, m4a, ogg, wma |

Simply drop your files into the `media/` folder and refresh the page.

### Media File Filtering

When loading files from the `media/` directory, a two-layer filtering process is applied:

1. **Server-side** (`server.js:51-53`): `readdirSync` filters out hidden files (names starting with `.`).
2. **Client-side** (`index.html:1400-1422`): After fetching the file list, unrecognized extensions are excluded. Only files matching one of the `Supported Formats` shown above are displayed; all others are silently dropped.

### Language

The UI resolves its display language with a fixed priority:

1. **Manual parameter** — `?lang=`, `?language=`, or `?l=` in the URL (e.g. `?lang=zh-CN`)
2. **Saved manual choice** — the `EN / 中文` button in the control bar, persisted in `localStorage`
3. **Browser language** — `navigator.language(s)`
4. **English** — guaranteed fallback

Supported values are `en` and `zh-CN` (any `zh-*` tag maps to Simplified Chinese); unsupported values fall through to the next priority.

## Project Structure

```
SelfShorts/
├── server.js         # HTTP server with byte-range support
├── index.html        # All frontend logic & styles
├── package.json      # Node metadata
├── media/            # Place your media files here
├── README.md
└── README.zh-CN.md
```

## Tech Stack

- **Backend:** Node.js (HTTP server, byte-range streaming up to 4MB chunks)
- **Frontend:** Vanilla JS, CSS3 (flexbox, animations, scroll-snap)
- **Dependencies:** Zero runtime dependencies

## Demo Data

The UI includes placeholder data generated at runtime:

- **Like/comment counts** — randomly generated per slide on each page load
- **Shuffle** — media items are randomly reordered on load and on `R` press
- **Comment content** — randomly selected from 5 hardcoded strings, displayed count is random
- **Usernames & avatars** — cycled from 4 preset profiles

## License

This project is licensed under the [MIT License](LICENSE).
