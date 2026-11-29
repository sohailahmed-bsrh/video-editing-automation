# Autonomous Video Editing & Cut Automation Engine

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)](https://www.python.org/)
[![React](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![FFmpeg](https://img.shields.io/badge/Media%20Core-FFmpeg-green?style=flat-square&logo=ffmpeg)](https://ffmpeg.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald?style=flat-square)](LICENSE)

An automated video post-production tool that accelerates content production. Ingests raw video footage, automatically detects and trims awkward pauses and filler words, generates word-by-word animated subtitles, and reformats widescreen video into viral short-form portrait clips.

---

## Post-Production Pipeline

```mermaid
flowchart LR
    A[Raw Video Ingestion] --> B[Audio Demuxing & Silence Detection]
    B --> C[Jump-Cut Splice & Lossless Stitching]
    C --> D[Speech-to-Text Subtitle Alignment]
    D --> E[Face-Tracking 9:16 Center Crop]
    E --> F[Burn-In Styled Dynamic Captions]
    F --> G[Rendered High-Engagement Short Clip]
```

---

## Interface Overview

<div align="center">
  <img src="frontend/src/assets/hero.png" alt="Video Editing Engine Interface" width="85%" style="border-radius: 8px; border: 1px solid #E2E8F0;"/>
  <br/>
  <em>Autonomous Video Editing Workspace: Timeline Splicing & Face Tracking Crop</em>
</div>

---

## Core Capabilities

- **Intelligent Silence Trimming**: Detects decibel dips below customizable thresholds (-35dB) and removes dead air with micro-crossfades to prevent audio clicks.
- **Dynamic Word-by-Word Captions**: Generates colorful karaoke-style animated captions that highlight each spoken word in real time.
- **Smart Re-Centering**: Uses OpenCV facial landmarks to keep speakers centered during automatic 16:9 to 9:16 vertical conversions.

---

## Local Setup & Reproduction

```bash
git clone https://github.com/sohailahmed-bsrh/video-editing-automation.git
cd video-editing-automation
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
npm --prefix frontend install
npm --prefix frontend run dev
```
---

## Author & Engineering Profile

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/359389843?v=4" width="115" height="115" style="border-radius: 50%; border: 3px solid #EA580C;" alt="Sohail Ahmed"/>
  <br/>
  <h3>Sohail Ahmed</h3>
  <p><strong>AI Engineer | Machine Learning Specialist | Full-Stack AI Developer</strong></p>
  <p>Specialized in autonomous multi-agent systems, multimodal generative AI, enterprise CRM platforms, and full-stack model deployment.</p>

  <p>
    <a href="https://github.com/sohailahmed-bsrh" target="_blank">
      <img src="https://img.shields.io/badge/GitHub-sohailahmed--bsrh-181717?style=flat-square&logo=github" alt="GitHub"/>
    </a>
    <a href="https://sohailahmed-bsrh.github.io/myportfolio/" target="_blank">
      <img src="https://img.shields.io/badge/Portfolio-Live%20Website-0284C7?style=flat-square&logo=google-chrome&logoColor=white" alt="Portfolio"/>
    </a>
    <a href="https://wa.me/923295619719" target="_blank">
      <img src="https://img.shields.io/badge/WhatsApp-%2B92%20329%205619719-25D366?style=flat-square&logo=whatsapp" alt="WhatsApp"/>
    </a>
    <a href="mailto:bsrh.tech@gmail.com">
      <img src="https://img.shields.io/badge/Email-bsrh.tech%40gmail.com-EA4335?style=flat-square&logo=gmail" alt="Email"/>
    </a>
  </p>

  <p>
    <em>Open for collaborative engineering, advanced ML/DL initiatives, and technical leadership roles worldwide.</em>
  </p>
</div>

---

### License
This repository is licensed under the [MIT License](LICENSE) - free for academic, enterprise benchmarking, and commercial deployment.
