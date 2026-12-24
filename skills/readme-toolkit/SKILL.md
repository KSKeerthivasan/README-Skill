---
name: readme-toolkit
description: Global catalog of curated GitHub tools, repos, badge systems, diagram-as-code engines, and screenshot mockup utilities for building industry-grade READMEs. Load whenever writing, redesigning, or upgrading a project README, architecture diagram, badge strip, or visual gallery — including choosing alternatives we researched for future repos.
---

# README Toolkit (Global Reference)

A reusable, progressive-disclosure toolkit of **both used and researched-but-unused** tools, repos, and visual patterns for producing sharp, developer-grade GitHub `README.md` files across any project.

> **Workflow:** Pair this toolkit with **`readme-writer`** (structure, pitch, quickstart) and **`content-humanizer`** (strip AI filler, tighten rhythm, add concrete metrics and honest limitations).

---

## 1. Badges & Tech Stack Strips

Avoid 10+ rainbow badges that clash with dark/minimal brand aesthetics.

### Preferred Pattern — Monochrome Signal Badges + `skillicons.dev` *(Used in Sentinel)*
- **Shields.io** (`badges/shields` · https://shields.io) — keep **3–4 signal badges** in unified dark charcoal:
  ```markdown
  [![CI](https://img.shields.io/badge/CI-passing-1C1C1F?style=flat-square&labelColor=09090B&logo=githubactions&logoColor=22C55E)](.github/workflows/ci.yml)
  [![Python](https://img.shields.io/badge/Python-3.12+-1C1C1F?style=flat-square&labelColor=09090B&logo=python&logoColor=FAFAFA)](https://python.org)
  [![FastAPI](https://img.shields.io/badge/FastAPI-0.141-1C1C1F?style=flat-square&labelColor=09090B&logo=fastapi&logoColor=FAFAFA)](https://fastapi.tiangolo.com)
  [![License](https://img.shields.io/badge/License-MIT-1C1C1F?style=flat-square&labelColor=09090B)](LICENSE)
  ```
- **Skill Icons** (`tandpfun/skill-icons` · https://skillicons.dev) — clean dark rounded icon row:
  ```markdown
  <p align="left">
    <img src="https://skillicons.dev/icons?i=python,fastapi,react,vite,tailwind,ts,docker,githubactions&theme=dark" alt="Tech Stack" height="36" />
  </p>
  ```
  *Note:* For ML/XAI tools without Skill Icons (e.g., `XGBoost`, `TreeSHAP`, `SMOTE`, `Recharts`), add a compact `<sub>` line right underneath.

### Alternative — Custom Obsidian SVG Stack Bar *(Zero external CDN dependency)*
- Hand-craft `docs/assets/tech-stack.svg` styled to the project's exact canvas/border palette (`#09090B`, `#111113`, `1px #27272A`). Best when external badge uptime or custom library logos matter.

---

## 2. Architecture, Pipeline & Sequence Diagrams

| Tool / Repo | Status | Best For | Install / Access |
| :--- | :--- | :--- | :--- |
| **D2** (`terrastruct/d2` · https://github.com/terrastruct/d2) | **Used** (`.d2` sources) | Clean declarative DSL, auto-layout, dark themes (`--theme 200`), crisp SVGs | `winget install Terrastruct.D2` → `d2 file.d2 out.svg --theme 200` |
| **Custom Dark-Obsidian SVGs** | **Used** (`docs/assets/*.svg`) | Pixel-perfect brand-matched diagrams with zero CLI/CDN failure risk | Hand-authored SVG embedded via `![Alt](docs/assets/name.svg)` |
| **Diagrams** (`mingrammer/diagrams` · https://github.com/mingrammer/diagrams) | **Saved for future** | Cloud & infrastructure diagrams scripted in Python with official AWS/GCP/K8s/tech icons | `winget install Graphviz.Graphviz && pip install diagrams` |
| **Structurizr DSL** (https://structurizr.com/dsl) | **Saved for future** | Enterprise **C4 Model** (Context → Container → Component) single source of truth | Web playground or `docker run -it --rm -p 8080:8080 -v ${PWD}:/usr/local/structurizr structurizr/lite` |
| **Excalidraw** (`excalidraw/excalidraw` · https://github.com/excalidraw/excalidraw) | **Saved for future** | Approachable hand-drawn architecture diagrams & ADRs; stores JSON in Git | https://excalidraw.com (export SVG directly into `docs/assets/`) |
| **Mermaid.js** (https://mermaid.live) | **Used / Alternative** | Quick native Markdown rendering directly inside GitHub READMEs | Use `flowchart LR` / `TD` / `sequenceDiagram` with custom `themeVariables` |

### GitHub Dual-Theme SVG Tip (Light & Dark Mode Safe)
```html
<p align="center">
  <img src="docs/assets/arch-light.svg#gh-light-mode-only" alt="Architecture" width="100%">
  <img src="docs/assets/arch-dark.svg#gh-dark-mode-only" alt="Architecture" width="100%">
</p>
```

---

## 3. Visual Gallery, Screenshots & Code Cards

| Tool / Repo | Status | Best For | Access |
| :--- | :--- | :--- | :--- |
| **Local Pillow (PIL) Browser Framer** (`docs/scripts/frame_screenshots.py`) | **Used** | Reproducible offline framing: dark macOS window chrome, traffic-light dots, address pill, rounded corners, hairline border, drop shadow | Python + `Pillow` (no accounts or uploads) |
| **Shotcandy** (open-source screenshot beautifier) | **Saved for future** | Quick browser-based macOS/Chrome screenshot frames + custom gradients | Search `shotcandy` on GitHub |
| **Snappify** (https://snappify.com) | **Saved for future** | Startup-style README hero images combining device mockups, arrows, and code callouts | Web app |
| **KromaStudio** (https://kromastudio.in) | **Saved for future** | Privacy-first client-side browser mockup + code snippet card generator | Web app |
| **Ray.so** (https://ray.so) & **Carbon** (https://carbon.now.sh) | **Saved for future** | Turning `curl` / API / Python examples into clean dark editorial snippet cards | Web app |
| **GitHub Actions Webpage Screenshot** | **Saved for future** | Auto-capturing live app screenshots in CI on every release | GitHub Marketplace Action |

---

## 4. Recommended README Checklist

1. **One-line pitch first** — what it does and for whom (no badge wall above the pitch).
2. **Minimal monochrome badges + `skillicons.dev`** (or custom SVG bar).
3. **Jump links** (`Why · Architecture · Quickstart · API · Benchmarks · Contributing`).
4. **Sharp architecture visuals** — prefer D2 / custom SVGs over dense ASCII boxes or cluttered Mermaid.
5. **Browser-framed screenshots** of the *actual* current UI (put legacy/static figures inside `<details>`).
6. **Copy-paste Quickstart** with expected output confirmed to run.
7. **Honest limitations & design decisions** — written with `content-humanizer` (no *robust, comprehensive, leverage, delve, seamless, furthermore*).
8. **Track all references & tools** in `docs/DESIGN_AND_TOOLS.md` for future maintainers.
