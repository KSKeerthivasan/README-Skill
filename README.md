# README Toolkit Skill

> An on-demand AI agent skill for writing enterprise-grade, visually distinct GitHub READMEs — complete with a 9-section blueprint, anti-repeat diagram taxonomy, and curated open-source tool catalog.

[![Version](https://img.shields.io/badge/Version-2.0-1C1C1F?style=flat-square&labelColor=09090B)](skills/readme-toolkit/SKILL.md)
[![Format](https://img.shields.io/badge/Format-SKILL.md-1C1C1F?style=flat-square&labelColor=09090B)](skills/readme-toolkit/SKILL.md)
[![Context](https://img.shields.io/badge/Context-On--Demand-1C1C1F?style=flat-square&labelColor=09090B&logo=githubactions&logoColor=22C55E)](#anti-repeat-diagram-matrix)
[![License](https://img.shields.io/badge/License-MIT-1C1C1F?style=flat-square&labelColor=09090B)](LICENSE)

---

[Why v2.0](#why-v20) · [Diagram Matrix](#anti-repeat-diagram-matrix) · [9-Section Blueprint](#9-section-enterprise-blueprint) · [Install](#install) · [Curated Repos](#curated-open-source-repos) · [Quality Gate](#quality-gate) · [Contributing](#contributing)

---

## Why v2.0

Most README skills make two mistakes:
1. They treat every visual as the same **5-box flowchart ending in a green box**.
2. They skip real production sections (`.env` configuration tables, testing/linting, `/health` & troubleshooting, `SECURITY.md`, modularity under 500 lines).

**`readme-toolkit` v2.0** fixes both. It enforces visual variety across **8 distinct diagram formats**, ships the **9-section enterprise blueprint** distilled from top open-source repos, and stays unloaded at zero token cost until you work on documentation.

---

## Anti-Repeat Diagram Matrix

![Anti-Repeat Diagram Matrix](docs/assets/diagram-selector.svg)

> Rule: never ship two identical box-row layouts in the same README. Match the visual format to the concept, use **one intentional accent color**, and support GitHub Light + Dark modes via `#gh-light-mode-only` / `#gh-dark-mode-only` or `<picture>`.

---

## 9-Section Enterprise Blueprint

Keep root `README.md` under **~400–500 lines**. Move deep API specs, ADRs, and runbooks into `docs/` and link out.

| # | Section | What Belongs Here |
| :---: | :--- | :--- |
| 1 | **Header & Project Identity** | Title, crisp 1-line value prop (*what + who*), 3–4 calm badges, visual preview above the fold |
| 2 | **Table of Contents** | Anchor links for repos > 150 lines |
| 3 | **Overview & Architecture** | Problem & solution, tech stack (`skillicons.dev` or table), diagram matched to the system |
| 4 | **Prerequisites & Quick Start** | Exact versions, < 5 min copy-paste install, `.env` / config table (never real secrets) |
| 5 | **Usage & Examples** | The 80% workflows (CLI, code snippets, `curl` request/response) |
| 6 | **Testing & QA** | Unit/integration/e2e commands + lint/format checks |
| 7 | **Deployment & Operations** | Docker/CI release flow, `/health` endpoints, logs/metrics, common setup fixes |
| 8 | **Repository Structure** | Compact annotated tree (`src/`, `tests/`, `infra/`, `docs/`) |
| 9 | **Governance & Support** | `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, owners/issues, `LICENSE` |

---

## Install

### Antigravity — Global (Windows PowerShell)

```powershell
git clone https://github.com/KSKeerthivasan/README-Skill.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills" | Out-Null
Copy-Item -Recurse "README-Skill\skills\readme-toolkit" "$env:USERPROFILE\.gemini\config\skills\"
```

### Antigravity — Global (Linux / macOS)

```bash
git clone https://github.com/KSKeerthivasan/README-Skill.git
mkdir -p ~/.gemini/config/skills
cp -r README-Skill/skills/readme-toolkit ~/.gemini/config/skills/
```

### Team / Project-Local

Copy `skills/readme-toolkit/` into `.agents/skills/` inside any repo and commit it.

---

## Curated Open-Source Repos

### Standards & Templates
| Repo | Purpose |
| :--- | :--- |
| [`matiassingers/awesome-readme`](https://github.com/matiassingers/awesome-readme) | Curated showcase of standout open-source READMEs |
| [`othneildrew/Best-README-Template`](https://github.com/othneildrew/Best-README-Template) | Most-starred customizable README template |
| [`RichardLitt/standard-readme`](https://github.com/RichardLitt/standard-readme) | Predictable community specification for repo docs |

### Terminal Demos & GIFs-as-Code
| Repo | Purpose |
| :--- | :--- |
| [`charmbracelet/vhs`](https://github.com/charmbracelet/vhs) | Scripted `.tape` files → crisp terminal GIF / MP4 / WebM demos |
| [`asciinema/asciinema`](https://github.com/asciinema/asciinema) | Lightweight `.cast` recordings where viewers can copy-paste text |

### Architecture, Schema & Multi-Format Diagrams
| Repo / Tool | Best For |
| :--- | :--- |
| [`terrastruct/d2`](https://github.com/terrastruct/d2) | Clean declarative DSL, auto-layout, dark themes (`--theme 200`), sketch mode |
| [`likec4/likec4`](https://github.com/likec4/likec4) | Interactive architecture-as-code DSL |
| [`yuzutech/kroki`](https://github.com/yuzutech/kroki) | Unified rendering API for PlantUML, Mermaid, Graphviz, BPMN, Excalidraw & more |
| [`mingrammer/diagrams`](https://github.com/mingrammer/diagrams) | Python-scripted cloud/infra blueprints (AWS, GCP, K8s icons via Graphviz) |
| [`structurizr/dsl`](https://structurizr.com/dsl) | Enterprise C4 model single source of truth |
| [`dbml/dbml`](https://github.com/dbml/dbml) | Database Markup Language → ER diagrams & SQL docs |
| [`excalidraw/excalidraw`](https://github.com/excalidraw/excalidraw) | Hand-drawn architecture whiteboards & ADRs (SVG/JSON) |
| [`mermaid-js/mermaid`](https://github.com/mermaid-js/mermaid) | Native GitHub Markdown (`sequenceDiagram`, `erDiagram`, `stateDiagram-v2`, `gitGraph`) |

### Badges, Icons & Screenshot Framing
| Tool | Purpose |
| :--- | :--- |
| [`badges/shields`](https://github.com/badges/shields) | Monochrome signal badges (`labelColor=09090B&color=1C1C1F&style=flat-square`) |
| [`tandpfun/skill-icons`](https://github.com/tandpfun/skill-icons) | Unified dark/light rounded tech-stack icon strips (`skillicons.dev`) |
| **Local Pillow Framer** | Offline macOS-style browser window chrome, corners & hairline borders |
| **Shotcandy / Snappify / KromaStudio** | Browser screenshot mockups, callouts & launch visuals |
| **Ray.so / Carbon** | Dark editorial `curl` / API / Python snippet cards |

---

## Quality Gate

Before shipping any README, confirm:
- [x] One-line pitch + calm badges + visual preview above the fold
- [x] **Distinct diagram types** — no identical recycled box-row templates
- [x] `.env` / configuration table present when applicable (zero real secrets)
- [x] Quickstart commands verified locally
- [x] Testing, linting, `/health`, and troubleshooting covered
- [x] Modular (`≤ 450–500` lines; deep docs inside `docs/`)
- [x] Humanized voice (paired with `readme-writer` + `content-humanizer`)

---

## Contributing

1. Fork this repo and branch from `main`.
2. Add new tools or patterns to `skills/readme-toolkit/SKILL.md` with exact repo URL and when to pick them.
3. Update the tables above and open a pull request.

## License

MIT License — see [`LICENSE`](LICENSE) for details.
