<div align="center">

# Chavan Srikar

<p align="center">
<picture>
  <source media="(min-width: 769px) and (prefers-color-scheme: light)" srcset="assets/hero-light-desktop.svg" />
  <source media="(max-width: 768px) and (prefers-color-scheme: light)" srcset="assets/hero-light-mobile.svg" />
  <source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/hero-dark-mobile.svg" />
  <img src="assets/hero-dark-desktop.svg" alt="AI-Native Software Engineer — building intelligent software, exploring hardware, turning ideas into working systems" width="100%" />
</picture>
</p>

<p>
  <a href="https://github.com/chavansrikar"><img src="https://img.shields.io/badge/GitHub-chavansrikar-181717?style=for-the-badge&logo=github" alt="GitHub: chavansrikar" /></a>
  <a href="https://www.linkedin.com/in/chavansrikar/"><img src="https://img.shields.io/badge/LinkedIn-chavansrikar-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn: chavansrikar" /></a>
  <a href="https://chavansrikar.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-Live-7C3AED?style=for-the-badge&logo=vercel" alt="Live portfolio" /></a>
  <a href="mailto:chavansrikar@gmail.com"><img src="https://img.shields.io/badge/Email-chavansrikar%40gmail.com-D14836?style=for-the-badge&logo=gmail" alt="Email" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/%F0%9F%93%8D-Bhongir%2C%20Telangana%2C%20India-orange?style=flat-square" alt="Location: Bhongir, Telangana, India" />
  <img src="https://img.shields.io/badge/Study-B.Tech%20CSE%20%28lateral%20entry%29-blueviolet?style=flat-square" alt="Studying B.Tech Computer Science and Engineering" />
  <img src="https://img.shields.io/badge/Open%20to-internships%20%26%20collaborations-brightgreen?style=flat-square" alt="Open to internships and collaborations" />
</p>

</div>

---

## Introduction

I'm an **AI-Native Software Engineer** — a B.Tech Computer Science and Engineering student interested in the space where software, AI and hardware meet. I frame a problem, research what already exists, design a solution, build it and debug it. AI agents are part of that loop: they compress implementation time, but they don't replace understanding, validation or decisions.

The work below is deliberately concrete: a NASA climate-data product that won first place, a browser piano built from scratch, gait analysis from ordinary phone video, healthcare operations software, and live client sites. I care about the unglamorous parts that make software dependable — data quality, service boundaries, state, timing, failure modes and deployment.

> **How I see it:** AI accelerates implementation. Engineering judgment, system understanding, validation and decision-making stay essential.

---

## What I build

- **Intelligent software** — computer vision, sequence models and LLM tool orchestration wrapped in interfaces people can use.
- **Full-stack systems** — from a local SQLite database or an audio clock to a deployed app with a real UI.
- **Software–hardware boundary experiments** — synthesis, input devices and physical computing as systems problems, not demos.
- **Developer tooling and open-source references** — utilities and curated guides that make the next build faster.

---

## Featured engineering projects

### 🛰️ ATLAS Earth — Be An Earth System Trend Detective 🏆

**NASA Space Apps Challenge 2026 · 1st place, Warangal local event · Team Ace Azael**
[Source](https://github.com/chavansrikar/Be-An-Earth-System-Trend-Detective-Team-Ace-Azael) · [Live app](https://atlas-ace-azael.vercel.app/)

NASA climate data is open but hard to read. ATLAS turns 30 years of it into an answer a person can act on: pick a variable and a place, then get the trend, a significance test, NASA imagery and a plain-language explanation. It tests **25 NASA POWER variables** at once with Benjamini–Hochberg correction, maps grid cell by cell, compares up to six places, and renders a Blue Marble globe with monthly GIBS overlays. Missing data stays labelled as missing; nothing is fabricated.

`TypeScript` · `React` · `Three.js` · `NASA POWER / GIBS / EONET` · `Vercel`

<p align="center">
<a href="https://atlas-ace-azael.vercel.app/?mode=globe">
<picture>
  <source media="(max-width: 768px)" srcset="assets/atlas-globe-spin-mobile.webp" type="image/webp" />
  <img src="assets/atlas-globe-spin.webp" alt="NASA Blue Marble globe with ATLAS Earth case-file hotspots" width="520" />
</picture>
</a>
<br><sub>Static still from ATLAS Earth — <a href="https://atlas-ace-azael.vercel.app/?mode=globe">open the live globe</a> to drag, zoom and explore the hotspots.</sub>
</p>

### ♫ PianoLab — a piano built from scratch

[Source](https://github.com/chavansrikar/pianolab)

<p align="center">
<img src="assets/pianolab.svg" alt="Keyboard input feeding a Web Audio synthesis engine, shown as a waveform and piano keys" width="100%" />
</p>

A complete piano in three dependency-free files: `index.html`, `styles.css` and `app.js`. Every sound is generated live with the Web Audio API — no audio files, no libraries, no build step. The `AudioContext` starts on the first gesture with `latencyHint: "interactive"`, all music is scheduled on the audio clock, and one animation loop drives the falling notes and key highlights from that same clock so picture and sound cannot drift. The metronome uses a look-ahead scheduler. Six instruments, a recorder, practice modes, remappable keys and four themes round it out.

**On the hardware angle, honestly:** there are no custom electronics in this repository. The physical interface is the machine's keyboard, pointer or touchscreen for input and its speakers for output. Everything between them is written in software. That boundary — keyboard mapping, key repeat, touch focus and autoplay policy — was the interesting engineering problem. If a separate physical build exists, it belongs here with its real parts list, not invented specs.

`JavaScript` · `Web Audio API` · `Audio-clock scheduling` · `CSS` · `Static hosting`

### 🦿 NGPME — Next-Gen Prosthetic Mobility Enhancer

[Source](https://github.com/chavansrikar/NGPME_major_project) · [Live demo](https://huggingface.co/spaces/srikarrr/NGPME_major_project)

Prosthetic users and clinicians normally need an expensive motion-capture lab to assess gait and fall risk. This system extracts 33 pose landmarks from an ordinary smartphone video with MediaPipe, derives 18+ biomechanical metrics, then combines an **LSTM classifier** and an **Isolation Forest** anomaly detector into a single fall-risk score — with an annotated video and charts as output.

`Python` · `Gradio` · `MediaPipe` · `OpenCV` · `TensorFlow` · `scikit-learn` · `SQLite` · `ffmpeg`

### 🏥 Bharat Health Detective Care

[Source](https://github.com/chavansrikar/Bharat-Health-Detective-Care)

Public-health capacity is usually invisible — facilities, workforce, screening and referrals sit in silos. This is an integrated operations picture with **17 screens**, eight role-based workspaces and a consent-led citizen portal. It is engineered properly: Gradio 5 over a strict service layer and SQLAlchemy 2 ORM (no SQL in UI callbacks), a referral state machine with urgency safety rules, 12 CSV exports and a deterministic demo reset.

`Python` · `Gradio 5` · `SQLAlchemy` · `SQLite` · `Pydantic` · `Plotly`

### 🌿 Dr. Shalini's Homoeopathy

[Source](https://github.com/chavansrikar/Dr_shalini) · [Live site](https://www.drshalinis.com)

A production rebuild of a real clinic's website — not a demo. The practice owner needed a fast modern site and a way to publish articles without calling a developer, so it ships with an embedded Sanity Studio at `/admin`. Next.js 15 App Router, strict TypeScript, Tailwind CSS 4, Framer Motion, react-hook-form + Zod and Vercel deployment.

`Next.js 15` · `TypeScript` · `Tailwind v4` · `Sanity CMS` · `Framer Motion`

### ✨ Portfolio

[Source](https://github.com/chavansrikar/portfolio) · [Live site](https://chavansrikar.github.io/portfolio/)

A React 19 + TypeScript portfolio with a custom ASCII engine, theme switcher, engineering philosophy and AI-native workflow sections, a PianoLab case study, tiered technical interests, focus-trapped dialogs and reduced-motion support. Content is centralised in one data file and deployed through GitHub Actions.

`React 19` · `TypeScript` · `Vite 8` · `Tailwind v4` · `anime.js` · `Framer Motion` · `Lenis`

---

## Software & hardware interests

I separate what I've shipped from what I'm still learning. Precision is more useful than a long list.

**Implemented:** AI-assisted development workflows · LLM tool orchestration · computer vision (MediaPipe, YOLOv8, OpenCV) · full-stack TypeScript and Python · Web Audio synthesis and audio-clock scheduling · SQLite/Postgres service layers · Vercel, Hugging Face Spaces and Render deployment.

**Learning:** multi-agent systems and agent coordination · local LLM experimentation · embedded systems and IoT fundamentals · distributed architecture · computer organisation and hardware architecture.

**Exploring:** agentic developer infrastructure · hardware–software integration · edge and on-device AI · emerging computing interfaces.

I am **studying** the hardware layer, not claiming hardware products. When there is a physical build to show, it will appear here with real components and evidence.

---

## AI-native development workflow

<p align="center">
<picture>
  <source media="(min-width: 769px) and (prefers-color-scheme: light)" srcset="assets/loop-light-desktop.svg" />
  <source media="(max-width: 768px) and (prefers-color-scheme: light)" srcset="assets/loop-light-mobile.svg" />
  <source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/loop-dark-mobile.svg" />
  <img src="assets/loop-dark-desktop.svg" alt="Engineering loop: frame, decompose, build, validate, ship" width="100%" />
</picture>
</p>

1. **Frame** — define the real stakeholder, constraints, edge cases and what "done" means. Agents summarise prior approaches; I decide the scope.
2. **Architect** — choose boundaries, data flow, state and failure handling. Agents draft alternatives; I pick and verify them.
3. **Build** — agents generate scaffolding, boilerplate and repetitive refactors. I read, understand and correct every line that ships.
4. **Validate** — reproduce bugs, reason about root cause, test against real data and failure scenarios. Agents widen the net; I decide what is correct.
5. **Ship** — deploy, watch real behaviour and iterate. Agents automate checks, docs and release chores under review.

---

## Technologies I actively use

**Languages:** Python · TypeScript · JavaScript · SQL · Java · C/C++ (foundational)

**AI / data:** TensorFlow / Keras · PyTorch · scikit-learn · Pandas / NumPy · OpenCV · MediaPipe · YOLOv8 · LLM tool orchestration

**Web / platform:** React · Next.js · Node.js / Express · Tailwind CSS · Framer Motion · SQLite · SQLAlchemy · Pydantic · Plotly · Gradio · Streamlit

**Tooling:** Git / GitHub · Docker · Linux / Bash · Vercel · Hugging Face Spaces · GitHub Actions · Web Audio API

---

## Current experiments & learning

- **PianoLab** — improving timing, latency reporting and practice flows; documenting the audio-clock architecture.
- **Agentic workflows** — multi-agent collaboration with explicit human review points.
- **Local models** — running and evaluating open models on personal hardware.
- **Embedded fundamentals** — computer architecture and the path from software to physical devices.

---

## Achievements & hackathons

| When | Milestone |
|---|---|
| **Nov 2026** | 🏆 **1st place**, NASA Space Apps Challenge 2026 — Warangal local event (ATLAS Earth) |
| **2026 — Present** | B.Tech CSE (lateral entry), ACE Engineering College — TG ECET rank 1965 |
| **2023 — 2026** | AI & ML Diploma, Samskruti College, Ghatkesar |
| **2025 — 2026** | Infosys Springboard — Intro to Deep Learning and Intro to AI |
| **2025** | Centum Foundation × Infosys SkillUp — selected trainee |
| **2026** | VBYLD 2026 state-level participant (8 of 13 in theme reached the final interview round) · MY Bharat Budget Quest (83%) |
| **2025** | Omnix Voice Assistant — team lead of six at the Diploma project expo |

---

## Open-source interests

I publish the tools and notes that make engineering work reproducible: [Tools-For-Hackathon](https://github.com/chavansrikar/Tools-For-Hackathon) (a curated toolkit from pitch to deployment), [python-fullstack-snippets](https://github.com/chavansrikar/python-fullstack-snippets), the [universal error explainer](https://github.com/chavansrikar/universal-error-explainer-tool), and the source for the projects above. I'm interested in developer tooling, documentation, ML/CV utilities and anything that lowers the cost of trying an idea. Clear READMEs and working examples matter more than badge counts.

---

## Contact

Open to internships, collaborations on AI/CV and audio systems, or any problem that needs a careful engineer and a working solution. Every link opens in a new tab.

<p align="center">
  <a href="https://github.com/chavansrikar"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/chavansrikar/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:chavansrikar@gmail.com"><img src="https://img.shields.io/badge/Email-chavansrikar%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://chavansrikar.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://huggingface.co/srikarrr"><img src="https://img.shields.io/badge/HuggingFace-srikarrr-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
</p>

---

<sub>
  <b>About this profile:</b> the hero and loop illustrations live in <code>assets/</code> as local SVGs with light/dark and desktop/mobile variants selected by <code>&lt;picture&gt;</code>; the project images are static files, and no third-party statistics or animated GIFs are used. Older drafts are kept in <code>archive/</code>.
</sub>
