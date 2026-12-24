<div align="center">

# 🎙️ DZ Subtitles Studio

**Generate animated, word-by-word subtitles built specifically for Algerian Darija — with clean Arabic + French mixed-script (RTL/LTR) rendering.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-libass-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)](https://ffmpeg.org)
[![Gemini](https://img.shields.io/badge/Gemini-Speech%20AI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev)
[![Remotion](https://img.shields.io/badge/Remotion-React%20Video-0B84F3?style=for-the-badge&logo=react&logoColor=white)](https://remotion.dev)
[![n8n](https://img.shields.io/badge/n8n-Workflows-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)

[Overview](#-what-is-this) • [Preview](#-preview) • [Project Structure](#-project-structure) • [Install](#-step-by-step-installation) • [Status & Roadmap](#-status--roadmap)

</div>

---

## 📖 What Is This?

Standard subtitle tools struggle with **Algerian Darija (الدارجة الجزائرية)** because people naturally mix Arabic, French, and slang in the same sentence. That usually breaks word timing or flips French words into the wrong order.

**DZ Subtitles Studio** handles the whole pipeline:
1. **Transcribes** speech using Google Gemini (with an offline `faster-whisper` fallback).
2. **Fixes mixed Arabic/French text direction (BiDi)** so words appear in the exact spoken order.
3. **Animates subtitles word-by-word** (karaoke pop, color highlight, rounded boxes, classic outlines) using bundled Arabic fonts like *Cairo*, *Almarai*, *Amiri*, and *Alexandria*.
4. **Exports** for video editors: direct MP4 burn-in, green screen (`#00FF00`), black screen (Screen blend), transparent alpha, or After Effects scripts.

---

## 🖥️ Preview

<div align="center">

![DZ Subtitles AI Studio](docs/images/dz_subtitles_studio.jpg)

*Web studio with safe-zone phone preview (TikTok / Reels / Shorts), font styling, and export options.*

![Arabic Karaoke Highlight](docs/images/arabic_karaoke_highlight.png)

*Example word-by-word karaoke highlight with clean Arabic shaping.*

</div>

---

## 📂 Project Structure

```text
subtitles-generator-/
├── core/                  # Transcription, Arabic/BiDi shaping, SRT/ASS builders, FFmpeg engine, AE script builder
├── fonts/                 # Bundled Arabic & display fonts (.ttf)
├── remotion/              # Optional React/Remotion subtitle composition
├── web/static/            # Browser UI files served by FastAPI
├── workflows/             # n8n automation workflows (Gemini & Whisper variants)
├── tests/                 # Pytest unit tests for API, SRT/ASS, transcriber, and video engine
├── docs/images/           # Preview screenshots
├── server.py              # FastAPI web server (port 8000)
├── cli.py                 # Command-line subtitle generator
├── run.py                 # Unified launcher helper
├── Dockerfile             # Container build definition
├── docker-compose.yml     # One-command Docker setup
├── start.bat / start.sh   # Quick launch scripts (Windows / Linux & macOS)
└── .env.example           # Environment variables template
```

---

## 🚀 Step-by-Step Installation

> **Compatibility:** Windows, macOS, and Linux. You need **Python 3.10+** and **FFmpeg** (with `libass`), or just **Docker Desktop**.

### Option 1: Docker (Easiest)

```bash
git clone https://github.com/Maliksouhildev/subtitles-generator-.git
cd subtitles-generator-
cp .env.example .env       # add your GEMINI_API_KEY
docker-compose up -d --build
```
Open **[http://localhost:8000](http://localhost:8000)**.

### Option 2: Local Python Setup

1. **Clone & install dependencies**
   ```bash
   git clone https://github.com/Maliksouhildev/subtitles-generator-.git
   cd subtitles-generator-
   pip install -r requirements.txt
   ```
2. **Verify FFmpeg is installed**
   ```bash
   ffmpeg -version
   ```
3. **Configure environment**
   ```bash
   cp .env.example .env
   ```
   Add your free key from Google AI Studio:
   ```ini
   GEMINI_API_KEY=your_gemini_api_key_here
   PORT=8000
   ```
4. **Start the app**
   - **Windows:** run `start.bat`
   - **macOS / Linux:** run `chmod +x start.sh && ./start.sh`
   - **Or directly:** `python server.py`
5. Open **[http://localhost:8000](http://localhost:8000)** in your browser.

### Quick CLI & Tests
```bash
# Run from terminal
python cli.py --input speech.mp3 --style karaoke --bg green --output subtitles_green.mp4

# Run tests
pytest
```

### Using Exports in Premiere Pro / DaVinci / CapCut
- **Green screen (`#00FF00`):** Place above your footage and apply *Ultra Key* (Premiere) or *3D Keyer* (DaVinci).
- **Black background:** Place above your footage and set blend mode to **Screen**.
- **Transparent alpha:** Use ProRes 4444 or WebM Alpha directly on the timeline.

---

## 📊 Status & Roadmap

```text
Progress: [█████████░] ~90% — Working studio, CLI, Docker & tests ready
```

- [x] Darija transcription (Gemini API + `faster-whisper` fallback)
- [x] Mixed Arabic/French BiDi text shaping
- [x] FastAPI web UI, CLI, and bundled Arabic fonts
- [x] Docker & `docker-compose.yml` support
- [x] Unit tests under `tests/` and n8n workflow exports
- [ ] Add GitHub Actions CI to run `pytest` on PRs
- [ ] Add a `LICENSE` file
- [ ] Document the Remotion renderer (`remotion/`) in more detail

---

## 🤝 Contributing

Found a Darija transcription bug, Arabic shaping edge case, or want to add a new animation preset? Open an issue or send a PR — please run `pytest` before submitting.

Maintained by [Maliksouhildev](https://github.com/Maliksouhildev).
