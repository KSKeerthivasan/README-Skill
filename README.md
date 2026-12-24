# README Toolkit Skill

> A portable, on-demand AI agent skill packing curated badge systems, diagram-as-code engines, and screenshot mockup tools for writing sharp, developer-grade GitHub READMEs.

[![License](https://img.shields.io/badge/License-MIT-1C1C1F?style=flat-square&labelColor=09090B)](LICENSE)
[![Format](https://img.shields.io/badge/Format-SKILL.md-1C1C1F?style=flat-square&labelColor=09090B)](skills/readme-toolkit/SKILL.md)
[![Token Cost](https://img.shields.io/badge/Context-On--Demand-1C1C1F?style=flat-square&labelColor=09090B)](https://github.com/KSKeerthivasan/README-Skill)

---

[Why This Exists](#why-this-exists) · [Install](#install) · [What's Inside](#whats-inside) · [Repos & Tools Catalog](#repos--tools-catalog) · [Example Prompts](#example-prompts) · [License](#license)

---

## Why This Exists

Most AI-generated READMEs look the same: a wall of rainbow badges, vague filler prose (*"robust, seamless, comprehensive"*), raw ASCII boxes, and plain unframed screenshots.

**`readme-toolkit`** solves that by giving your coding agent a lightweight, progressive-disclosure playbook:
- **Zero token bloat** on normal coding tasks — only loads when you ask to write or polish docs.
- **Concrete aesthetic standards** — monochrome obsidian badges, `skillicons.dev` dark icon rows, and browser-framed screenshots.
- **Curated tool memory** — remembers both the tools we actually used *and* the strong alternatives worth picking for other stacks (cloud infra, C4 enterprise models, hand-drawn ADRs).

---

## Install

Clone the repo or copy `skills/readme-toolkit/` into your agent's global skills directory.

### Antigravity (Global — All Projects)

```powershell
git clone https://github.com/KSKeerthivasan/README-Skill.git
Copy-Item -Recurse "README-Skill\skills\readme-toolkit" "$env:USERPROFILE\.gemini\config\skills\"
```

### Linux / macOS

```bash
git clone https://github.com/KSKeerthivasan/README-Skill.git
mkdir -p ~/.gemini/config/skills
cp -r README-Skill/skills/readme-toolkit ~/.gemini/config/skills/
```

### Project-Local (Team Shared)

Copy `skills/readme-toolkit/` into `.agents/skills/` inside any repository and commit it.

---

## What's Inside

```text
README-Skill/
├── skills/
│   └── readme-toolkit/
│       └── SKILL.md       # Full on-demand agent skill definition
├── LICENSE                # MIT License
├── .gitignore
└── README.md
```

---

## Repos & Tools Catalog

### Badges & Stack Strips
| Tool | Repo / Site | Purpose |
| :--- | :--- | :--- |
| **Shields.io** | [`badges/shields`](https://github.com/badges/shields) | Monochrome obsidian signal badges (`CI`, `License`, runtime version) |
| **Skill Icons** | [`tandpfun/skill-icons`](https://github.com/tandpfun/skill-icons) | Uniform dark rounded tech-stack icon rows (`skillicons.dev`) |

### Architecture, Pipeline & Sequence Diagrams
| Tool | Repo / Site | Best For |
| :--- | :--- | :--- |
| **D2** | [`terrastruct/d2`](https://github.com/terrastruct/d2) | Declarative DSL with auto-layout and dark SVG export (`--theme 200`) |
| **Diagrams** | [`mingrammer/diagrams`](https://github.com/mingrammer/diagrams) | Python-scripted cloud/infra blueprints (AWS, GCP, K8s icons via Graphviz) |
| **Excalidraw** | [`excalidraw/excalidraw`](https://github.com/excalidraw/excalidraw) | Hand-drawn architecture whiteboards & ADRs (SVG/JSON) |
| **Structurizr DSL** | https://structurizr.com/dsl | Enterprise C4 model diagrams-as-code |
| **Mermaid.js** | https://mermaid.live | Native GitHub Markdown rendering + dark/light theme swap |

### Visual Gallery & Code Cards
| Tool | Site / Source | Best For |
| :--- | :--- | :--- |
| **Local Pillow Framer** | Python + `Pillow` | Offline dark macOS browser-window framing with shadows & hairline borders |
| **Shotcandy** | Open-source (GitHub) | Quick browser-based screenshot framing + gradients |
| **Snappify** | https://snappify.com | Device mockups, callouts, and hero graphics |
| **KromaStudio** | https://kromastudio.in | Client-side browser mockup + code snippet cards |
| **Ray.so / Carbon** | https://ray.so · https://carbon.now.sh | Clean dark editorial `curl` / code snippet cards |

---

## Example Prompts

Once installed, any of these naturally trigger `readme-toolkit`:

- *"Write an industry-grade README for this repo."*
- *"Replace these rainbow badges with monochrome badges and a dark icon row."*
- *"Upgrade the architecture diagrams using D2 or Diagrams."*
- *"Frame my app screenshots for the README visual gallery."*

Pair it with **`readme-writer`** (structure & quickstart) and **`content-humanizer`** (authentic developer voice) for best results.

---

## License

MIT License — see [`LICENSE`](LICENSE) for details.
