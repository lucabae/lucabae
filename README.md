<div align="center">
  <img src="./github-header-image.svg" alt="Luca Baeyens, software and ML engineer" width="100%">
</div>

## About

I'm **Luca Baeyens** ([lucabae](https://lucabae.com)), a Software & ML Engineer at [Euron](https://euron.world) based in Madrid. I've been writing code since 2022, before university: I started with the web because it was the fastest way to ship something real, and stayed with the backend: APIs, data models, authentication, integrations and deployment.

I study Software Engineering at UPM (ETSISI) and teach Python and C to university students. At Euron I build proprietary ML systems end-to-end: custom 1D Convolutional Autoencoders & 1D-ResNets for multichannel time-series anomaly detection (PyTorch + FastAPI), from-scratch Wake-on-Word models (DS-CNN on Log-Mel + ~3,000-min synthetic TTS/noise pipeline), 90 dB-resilient voice pipelines (Silero VAD ONNX), and dataset-heavy LLM+RAG tooling. I work mainly in Python, with C for the low-level parts, and I run my own Linux machines: Docker, Bash, self-hosting on a VPS.

On the personal side, I'm moving into robotics from the software side: PyTorch, TorchVision and MuJoCo for simulation, perception and control, plus the maths underneath. Harvard CS50x, 2026.

## Projects

### [Mappex](https://github.com/lucabae/mappex)

Indoor object mapping in MuJoCo with a simulated Skydio X2. Generates synthetic training images, detects objects with YOLO, projects detections into world coordinates using depth, and merges observations into a top-down map.

### [Studyist](https://github.com/lucabae/studyist)

Local-first study workspace. FastAPI, SQLite with FTS5, JWT auth, Hoy dashboard, CalDAV sync with iCloud, spaced-repetition flashcards and an in-browser Python runner powered by Pyodide. Includes a pytest suite.

### [jev-youtube](https://github.com/lucabae/jev-youtube)

Zero-build Manifest V3 Chrome and Safari extension that filters the YouTube home feed using vision models via OpenRouter, with local caching, cost caps, allow/block lists and a steer-taste feedback loop.

### [MuSnatch](https://github.com/lucabae/MuSnatch)

Native macOS menu bar app in Swift. Drop a Spotify track or YouTube video to fetch its artwork, title and BPM, trim the audio on an interactive waveform, and export a sample-accurate MP3 with cover art and ID3 tags intact.

### [reNote](https://github.com/lucabae/reNote)

A reMarkable 2 as a floating page on your desktop, over USB-C. Live ink into a macOS HUD, saved pages with their original strokes, a handwritten command mode and handoff to an AI agent.

## Stack

```text
Backend    Python · FastAPI · Django · Flask · REST · JWT · SQLite · PostgreSQL
ML & Sim   Python · PyTorch · TorchVision · MuJoCo · OpenCV · NumPy
Systems    C · Linux
Frontend   React · TypeScript · Tailwind CSS
Desktop    Swift · macOS
Infra      Docker · Linux · Bash · Cloudflare · VPS · self-hosting
Tools      Git · pytest · Selenium · ffmpeg
```

## Links

- Portfolio: [lucabae.com](https://lucabae.com)
- Email: [me@lucabae.com](mailto:me@lucabae.com)
- LinkedIn: [lucabae](https://www.linkedin.com/in/lucabae/)
