<div align="center">

<img src="./logo.PNG" alt="NoirStudio Logo" width="180" />

# NoirStudio

**All-in-One Creative Web Workstation**  
*Part of the **NoirSuite** ecosystem by **NNTW***

[![Single File](https://img.shields.io/badge/Architecture-Single--File%20HTML-000000?style=flat-square&logo=html5&logoColor=white)](#)
[![Client-Side](https://img.shields.io/badge/Processing-100%25%20Client--Side-111111?style=flat-square)](#)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20CDN-1a1a1a?style=flat-square)](#)
[![Languages](https://img.shields.io/badge/Languages-8%20Built--in-222222?style=flat-square)](#)
[![UI](https://img.shields.io/badge/Design-Liquid%20Glass-333333?style=flat-square)](#)

</div>

---

## Overview

**NoirStudio** is an all-in-one multimedia editing and coding web workstation packed into a **single HTML file**. No heavy desktop software installation, no external CDN dependencies, and zero server uploads — every audio edit, video grade, code preview, and Git snapshot runs 100% locally in your browser with complete privacy.

Crafted with the minimalist, high-contrast **NoirSuite Liquid Glass** design language on a deep OLED black (`#000000`) canvas, delivering a fluid experience across both desktop and mobile devices.

---

## Core Features

### 1. Audio Studio
- Interactive **waveform visualizer** with direct **In / Out** trim controls.
- Real-time **bass-reactive edge glow** feedback.
- Adjustable playback speed/pitch, master volume, **3-Band EQ (Bass / Mid / Treble)**, and Fade In / Fade Out.
- Built-in presets (**Original**, **Slowed**, **Sped Up**, **Bass Boost**) and an instant **Demo Beat** generator.
- Export uncompressed **WAV** audio files directly from the browser.

### 2. Video Studio
- Real-time HTML5 Canvas **video compositor**.
- Timeline **In / Out** trimming, 90° rotation, horizontal flip, and cinematic **Noir Presets** (*Noir B&W*, *Cyber Teal*, *Warm Cinema*, *High Contrast*).
- Live **Text Overlay** with customizable font size, color, and position.
- Built-in **Demo Video** generator, instant **PNG** frame snapshots, and **WebM** video export.

### 3. Code, HTML, Markdown & Mini Git Studio
- Multi-file workspace management with drag-and-drop auto-routing.
- Code editor with line numbers, Tab indentation, and **Find / Replace**.
- Instant **Live Preview** for **HTML** (auto-injecting `style.css` & `app.js`) and **Markdown** (`README.md`).
- **Local Mini Git**: create **Commit Snapshots**, inspect line-by-line changes with the **Diff Viewer**, and restore previous states via **Checkout**.

### 4. Interface & Experience
- **NoirSuite Liquid Glass**: `blur(32px) saturate(180%)` frosted glass surfaces with crisp 1px specular borders.
- **Fullscreen Stage + Floating HUD**: Floating top Pill HUD, bottom Dock, and right-side **Control Center** (automatically adapts into a touch-friendly **Bottom-Sheet** on mobile).
- **Display Modes**: Seamless **Dark (OLED) / Light / Auto** theme switching and **Zen Mode (`H`)** to hide all HUD elements.
- **8 Built-in Languages**: Instant switching across Vietnamese, English, Japanese, Korean, Chinese, French, Spanish, and German.

---

## Quick Start

Because the entire application lives inside a single zero-CDN HTML file, you can run it immediately:

1. Download `index.html` (or `omni_studio.html`) from this repository.
2. Double-click to open it directly in any modern browser (**Chrome**, **Edge**, **Safari**, **Firefox**).

Or deploy via **GitHub Pages** / run locally:

```bash
# Clone the repository
git clone https://github.com/<your-username>/NoirStudio.git
cd NoirStudio

# Serve locally (optional)
npx serve .
```

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `1` – `4` | Switch between **Overview**, **Audio**, **Video**, and **Code & Git** |
| `Space` | Play / Pause in Audio & Video Studio |
| `H` | Toggle **Zen Mode** (hide all HUD & Dock) |
| `T` | Cycle theme (**Dark / Light / Auto**) |
| `B` | Open **Feedback & Contact** modal |
| `Ctrl + S` / `⌘ + S` | Quick save & commit active file in Code Studio |

---

## Tech Stack

- **Core**: Vanilla HTML5, CSS3 (Liquid Glass), JavaScript (ES6+)
- **Audio Engine**: Web Audio API, `OfflineAudioContext` (client-side 16-bit PCM WAV encoder)
- **Video Engine**: HTML5 Canvas 2D Compositor, `MediaRecorder` API (WebM & PNG export)
- **Brand Identity**: Embedded minimalist SVG Favicon with automatic 180×180 PNG rendering for Apple Touch & Shortcut icons

---

## NoirSuite Ecosystem

**NoirStudio** is part of the minimalist **NoirSuite** web ecosystem created by **NNTW**:

- **NoirLight** — Fullscreen studio softbox & lighting tool with real-time color temperature and brightness control.
- **NoirFlash** — Minimalist Liquid Glass flash & ambient color panel for photography and video.
- **NoirBass** — Immersive audio experience with real-time bass-reactive visual feedback.
- **NoirStudio** — All-in-one creative workstation for Audio, Video, Code & Mini Git.

---

## Contact & Feedback

For feedback, bug reports, or collaboration inquiries:

- **Author**: NNTW · NoirSuite Creator
- **Email**: [noirsuite@hotmail.com](mailto:noirsuite@hotmail.com)
- **TikTok**: [@nnt.nw](https://www.tiktok.com/@nnt.nw)

---

<div align="center">
  <sub>Crafted with precision by <strong>NNTW</strong> · <strong>NoirSuite Ecosystem</strong></sub>
</div>
