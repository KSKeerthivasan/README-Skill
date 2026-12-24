# README Toolkit Skill

> A portable, on-demand AI agent skill for turning raw repositories into sharp, developer-grade GitHub READMEs — with monochrome badges, dark-obsidian architecture diagrams, and browser-framed screenshots.

[![Format](https://img.shields.io/badge/Format-SKILL.md-1C1C1F?style=flat-square&labelColor=09090B)](skills/readme-toolkit/SKILL.md)
[![Loading](https://img.shields.io/badge/Context-On--Demand-1C1C1F?style=flat-square&labelColor=09090B&logo=githubactions&logoColor=22C55E)](#workflow)
[![License](https://img.shields.io/badge/License-MIT-1C1C1F?style=flat-square&labelColor=09090B)](LICENSE)

<p align="left">
  <img src="https://skillicons.dev/icons?i=markdown,python,github,githubactions,docker,svg&theme=dark" alt="Supported Tools" height="34" />
</p>

<sub>Diagram &amp; framing ecosystem: <code>D2</code> · <code>Diagrams</code> · <code>Structurizr</code> · <code>Excalidraw</code> · <code>Mermaid</code> · <code>Pillow</code> · <code>Shotcandy</code> · <code>Snappify</code></sub>

---

[Why This Exists](#why-this-exists) · [Workflow](#workflow) · [Quickstart](#quickstart) · [Repos & Tools](#repos--tools-catalog) · [Patterns](#ready-to-use-patterns) · [Checklist](#readme-checklist) · [Contributing](#contributing)

---

## Why This Exists

Ask a coding agent to write a README without guidance and you usually get the same result: ten rainbow badges fighting for attention, stiff filler prose (*"robust, seamless, comprehensive, leverage"*), ASCII box diagrams that break on mobile, and raw unframed screenshots.

**`readme-toolkit`** fixes that at the system level. Install it once in your agent's global skills folder and it sits quietly at zero token cost until you actually ask for docs. When triggered, it recalls both the exact tools already proven in production READMEs and the best alternatives for future projects (cloud infra, C4 enterprise models, hand-drawn ADRs).

---

## Workflow

![README Toolkit On-Demand Workflow](docs/assets/workflow.svg)

---

## Quickstart

Clone the repo and copy `skills/readme-toolkit/` into your global Antigravity skills directory so every project on your machine can use it automatically.

### Windows (PowerShell)

```powershell
git clone https://github.com/KSKeerthivasan/README-Skill.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills" | Out-Null
Copy-Item -Recurse "README-Skill\skills\readme-toolkit" "$env:USERPROFILE\.gemini\config\skills\"
```

Expected path after install:

```text
C:\Users\<You>\.gemini\config\skills\readme-toolkit\SKILL.md
```

### Linux / macOS

```bash
git clone https://github.com/KSKeerthivasan/README-Skill.git
mkdir -p ~/.gemini/config/skills
cp -r README-Skill/skills/readme-toolkit ~/.gemini/config/skills/
```

### Project-Local (Team Shared)

Copy `skills/readme-toolkit/` into `.agents/skills/` inside any repo and commit it so everyone on the team shares the same README standard.

---

## Repos & Tools Catalog

Every tool saved inside [`SKILL.md`](skills/readme-toolkit/SKILL.md) — covering both what we use by default and strong alternatives saved for specific repo needs.

### Badges & Tech Stack Strips

| Tool | Repo / Site | When to Use |
| :--- | :--- | :--- |
| **Shields.io** | [`badges/shields`](https://github.com/badges/shields) | 3–4 calm monochrome obsidian signal badges (`CI`, `License`, runtime) |
| **Skill Icons** | [`tandpfun/skill-icons`](https://github.com/tandpfun/skill-icons) | Uniform dark rounded tech-stack icon row (`skillicons.dev`) |
| **Custom SVG Stack Bar** | Local `docs/assets/*.svg` | When you need zero external CDN dependency or logos not in Skill Icons (e.g., `XGBoost`, `TreeSHAP`) |

### Architecture, Pipeline & Sequence Diagrams

| Tool | Repo / Site | Best For |
| :--- | :--- | :--- |
| **D2** | [`terrastruct/d2`](https://github.com/terrastruct/d2) | Declarative DSL with auto-layout and dark SVG export (`--theme 200`) |
| **Custom Dark SVGs** | Local `docs/assets/*.svg` | Pixel-perfect brand-matched diagrams that render identically offline and on GitHub |
| **Diagrams** | [`mingrammer/diagrams`](https://github.com/mingrammer/diagrams) | Python-scripted cloud/infra diagrams with official AWS, GCP, K8s icons (needs Graphviz) |
| **Structurizr DSL** | https://structurizr.com/dsl | Enterprise C4 model (Context → Container → Component) as code |
| **Excalidraw** | [`excalidraw/excalidraw`](https://github.com/excalidraw/excalidraw) | Hand-drawn architecture whiteboards & ADRs (exports SVG/JSON) |
| **Mermaid.js** | https://mermaid.live | Quick native Markdown diagrams directly inside GitHub |

### Visual Gallery, Screenshots & Code Cards

| Tool | Source / Site | Best For |
| :--- | :--- | :--- |
| **Local Pillow Framer** | Python + `Pillow` | Offline dark macOS browser-window framing with traffic lights, rounded corners, and hairline borders |
| **Shotcandy** | Open-source (GitHub) | Quick browser-based screenshot framing + background gradients |
| **Snappify** | https://snappify.com | Device mockups, callout arrows, and launch hero graphics |
| **KromaStudio** | https://kromastudio.in | Client-side browser mockup + code snippet cards |
| **Ray.so / Carbon** | https://ray.so · https://carbon.now.sh | Dark editorial `curl` / API / Python snippet cards |
| **Webpage Screenshot Action** | GitHub Marketplace | Auto-capturing live app screenshots in CI on every release |

---

## Ready-to-Use Patterns

<details>
<summary><strong>Monochrome Obsidian Badges + <code>skillicons.dev</code> Strip</strong></summary>

```markdown
[![CI](https://img.shields.io/badge/CI-passing-1C1C1F?style=flat-square&labelColor=09090B&logo=githubactions&logoColor=22C55E)](.github/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3.12+-1C1C1F?style=flat-square&labelColor=09090B&logo=python&logoColor=FAFAFA)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-1C1C1F?style=flat-square&labelColor=09090B)](LICENSE)

<p align="left">
  <img src="https://skillicons.dev/icons?i=python,fastapi,react,vite,tailwind,ts,docker,githubactions&theme=dark" alt="Tech Stack" height="36" />
</p>
```
</details>

<details>
<summary><strong>GitHub Dark / Light Mode SVG Swapping</strong></summary>

```html
<p align="center">
  <img src="docs/assets/arch-light.svg#gh-light-mode-only" alt="Architecture" width="100%">
  <img src="docs/assets/arch-dark.svg#gh-dark-mode-only" alt="Architecture" width="100%">
</p>
```
</details>

---

## README Checklist

1. **One-line pitch first** — state what the repo does and for whom before anything else.
2. **Minimal monochrome badges** + `skillicons.dev` (never a 10-color badge wall).
3. **Jump links** right beneath the hero for fast scanning.
4. **Sharp diagrams** — prefer D2 or custom SVGs over dense ASCII boxes.
5. **Browser-framed current screenshots** — tuck archived/legacy outputs into `<details>`.
6. **Copy-paste quickstart** with verified expected output.
7. **Honest limitations** — written without AI filler (*robust, seamless, leverage, delve, furthermore*).
8. **Design & tool log** in `docs/DESIGN_AND_TOOLS.md` for future maintainers.

---

## Example Prompts

Once installed, ask naturally:

- *"Write an industry-grade README for this repo using `/readme-toolkit`."*
- *"Replace these rainbow badges with monochrome badges and a dark icon row."*
- *"Upgrade the architecture diagrams using D2 or Diagrams."*
- *"Frame my app screenshots for the README visual gallery."*

Pair it with **`readme-writer`** (structure & quickstart) and **`content-humanizer`** (authentic developer voice) for the sharpest results.

---

## Project Structure

```text
README-Skill/
├── docs/
│   └── assets/
│       └── workflow.svg       # Dark-obsidian skill workflow diagram
├── skills/
│   └── readme-toolkit/
│       └── SKILL.md           # On-demand global agent skill
├── LICENSE                    # MIT License
├── .gitignore
└── README.md
```

---

## Limitations

- **Static tool catalog:** External URLs and CDN services (`skillicons.dev`, `shields.io`, web mockup tools) can change over time — update `SKILL.md` whenever you adopt a better tool.
- **No bundled binaries:** Installing `D2` or `Diagrams` (`Graphviz`) happens per machine as needed.

---

## Contributing

Found a sharper open-source README tool, badge pattern, or diagram engine?

1. Fork this repo and branch from `main`.
2. Add the tool to `skills/readme-toolkit/SKILL.md` with its exact repo URL and when to pick it.
3. Mirror it in the catalog table above and open a pull request.

---

## License

MIT License — see [`LICENSE`](LICENSE) for details.
