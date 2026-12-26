---
name: readme-toolkit
description: Enterprise-grade README architecture, anti-repeat diagram taxonomy, and curated GitHub tool catalog (badges, D2, LikeC4, Kroki, DBML, VHS terminal GIFs, Asciinema, Diagrams, Structurizr, Excalidraw, screenshot framers). Load whenever writing, redesigning, or auditing a project README, choosing non-generic diagrams, or adding visual demos.
---

# README Toolkit (v2.1 — Enterprise, Anti-Repeat & Signature Identity)

A global, progressive-disclosure system for writing **industry-grade, visually distinct GitHub `README.md` files** — grounded in top open-source documentation standards (`standard-readme`, `Best-README-Template`, `awesome-readme`).

> **Workflow:** Always pair with **`readme-writer`** (pitch & quickstart clarity) and **`content-humanizer`** (strip AI filler, add real metrics and honest trade-offs).

---

## 1. Anti-Repeat Visual Rules (NEVER Ship Identical Diagrams)

Do **not** reuse a generic "5 dark rounded rectangles in a row ending in a green-bordered box." Every diagram must earn its visual form:

1. **Match diagram type to the concept:**
   - Components / Zones → **Layered Architecture / C4** (nested boundaries, DB cylinders, external actors)
   - Request / Auth / Async flow → **Sequence Diagram** (lifelines, activation bars, sync vs dashed async arrows)
   - Database / Schema → **ER Diagram** (`dbml/dbml` or Mermaid `erDiagram` with PK/FK & cardinality)
   - Lifecycle / Job / Order → **State Machine** (`stateDiagram-v2` with transitions & guards)
   - CLI / Terminal Tool → **Scripted Demo GIF / Cast** (`charmbracelet/vhs` `.tape` or `asciinema`)
   - CI/CD / ML / ETL → **Multi-Stage DAG** (parallel branches, gates, artifact outputs)
   - Comparison / Matrix → **Grid / Taxonomy Matrix** (no arrows needed!)
   - Branching / Releases → **Git Graph / Timeline**
2. **Never repeat the same layout twice in one README.** If diagram 1 is a left-to-right topology, diagram 2 must be a sequence, matrix, state machine, ER schema, or terminal GIF.
3. **One intentional accent per project.** Match the project's actual brand hue (or GitHub's `#0d1117` slate) — never hardcode a neon-green ending box across unrelated repos.
4. **Native GitHub Light + Dark Mode Support:**
   - **URL Fragment Swap (recommended for SVGs):**
     ```markdown
     ![Architecture](docs/assets/arch-light.svg#gh-light-mode-only)
     ![Architecture](docs/assets/arch-dark.svg#gh-dark-mode-only)
     ```
   - **HTML `<picture>` Tag:**
     ```html
     <picture>
       <source srcset="docs/assets/arch-dark.svg" media="(prefers-color-scheme: dark)">
       <img src="docs/assets/arch-light.svg" alt="Architecture">
     </picture>
     ```
   - **Self-Adapting SVG (`<defs><style>`):** Embed `@media (prefers-color-scheme: dark)` directly inside a single SVG file.

---

## 2. The 9-Section Enterprise README Blueprint

Target **≤ 400–500 lines** in root `README.md`. Offload deep API specs, ADRs, and runbooks into `docs/` and link out.

1. **Header & Project Identity** — Name, crisp 1-line value proposition (*what + who*), **3–4 calm status badges** (CI, coverage/version, runtime, license), and **1 high-impact visual above the fold** (demo GIF, framed UI screenshot, or architecture diagram).
2. **Table of Contents** — Scannable anchor links for repos > 150 lines.
3. **Overview & System Architecture** — Problem & solution, core tech stack (`skillicons.dev` or clean stack table), high-level architecture diagram(s) matched to the system.
4. **Prerequisites & Local Setup (Quick Start)** — Exact runtime versions (`Python 3.12+`, `Node >= 20`, `Docker`), copy-paste install commands (< 5 min to running), and a **Configuration / `.env` table** (never commit real secrets):
   | Variable | Description | Example | Required |
   | :--- | :--- | :--- | :---: |
   | `DATABASE_URL` | PostgreSQL connection string | `postgres://user:pass@localhost:5432/db` | Yes |
   | `API_TIMEOUT_MS` | Upstream request timeout | `5000` | No |
5. **Usage & Examples** — The 80% real-world workflows (CLI commands, code snippets, `curl` request/response payloads). Link `/docs` for edge cases.
6. **Testing & Quality Assurance** — Exact commands for unit, integration, e2e tests, plus linting/formatting checks.
7. **Deployment & Operations** — Docker/build/release commands, CI/CD triggers, health-check endpoints (`/health`), logs/metrics pointers, and fixes for common setup errors.
8. **Repository Structure** — Compact annotated directory tree (`src/`, `tests/`, `infra/`, `docs/`).
9. **Governance, Contributing & Support** — Branching/commit conventions, links to `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `ARCHITECTURE.md` (if large), ownership/support channels, and explicit `LICENSE`.

---

## 3. Curated Open-Source Repos & Tools Catalog

### README Standards, Templates & Inspiration
| Repo | URL | Use For |
| :--- | :--- | :--- |
| **`awesome-readme`** | https://github.com/matiassingers/awesome-readme | Curated showcase of standout open-source READMEs |
| **`Best-README-Template`** | https://github.com/othneildrew/Best-README-Template | Most-starred customizable README starter template |
| **`standard-readme`** | https://github.com/RichardLitt/standard-readme | Predictable community specification for repo docs |

### Terminal Demos & GIFs-as-Code
| Repo | URL | Use For |
| :--- | :--- | :--- |
| **`charmbracelet/vhs`** | https://github.com/charmbracelet/vhs | Scripted `.tape` files → crisp terminal GIFs / MP4 / WebM automatically |
| **`asciinema/asciinema`** | https://github.com/asciinema/asciinema | Lightweight `.cast` terminal recordings where viewers can copy-paste text |

### Architecture, Schema & Multi-Format Diagram Engines
| Repo / Tool | URL | Best Diagram Type |
| :--- | :--- | :--- |
| **`terrastruct/d2`** | https://github.com/terrastruct/d2 | Clean declarative DSL, auto-layout, dark themes (`--theme 200`), sketch mode |
| **`likec4/likec4`** | https://github.com/likec4/likec4 | Interactive architecture-as-code DSL for modern software systems |
| **`yuzutech/kroki`** | https://github.com/yuzutech/kroki | Unified API rendering PlantUML, Mermaid, Graphviz, BPMN, Excalidraw, BlockDiag, ActDiag |
| **`mingrammer/diagrams`** | https://github.com/mingrammer/diagrams | Python-scripted cloud/infra blueprints (AWS, GCP, Azure, K8s icons via Graphviz) |
| **`structurizr/dsl`** | https://structurizr.com/dsl | Enterprise **C4 Model** single source of truth (Context → Container → Component) |
| **`dbml/dbml`** | https://github.com/dbml/dbml | Database Markup Language → clean ER diagrams & SQL docs |
| **`excalidraw/excalidraw`** | https://github.com/excalidraw/excalidraw | Hand-drawn architecture whiteboards & ADRs (SVG/JSON in Git) |
| **`mermaid-js/mermaid`** | https://github.com/mermaid-js/mermaid | Native GitHub Markdown (`sequenceDiagram`, `erDiagram`, `stateDiagram-v2`, `gitGraph`) |

### Badges, Icons & Screenshot Mockups
| Repo / Tool | URL | Use For |
| :--- | :--- | :--- |
| **`badges/shields`** | https://github.com/badges/shields | Calm monochrome signal badges (`labelColor=09090B&color=1C1C1F&style=flat-square`) |
| **`tandpfun/skill-icons`** | https://github.com/tandpfun/skill-icons | Unified dark/light rounded icon strips (`skillicons.dev`) |
| **Local Pillow Framer** | Python + `Pillow` | Offline macOS-style browser window chrome, rounded corners & hairline borders |
| **Shotcandy** | Open-source (GitHub) | Quick browser-based screenshot framing + gradients |
| **Snappify** | https://snappify.com | Device mockups, callouts & launch hero visuals |
| **KromaStudio** | https://kromastudio.in | Client-side browser mockup + code snippet cards |
| **Ray.so / Carbon** | https://ray.so · https://carbon.now.sh | Dark editorial `curl` / API / Python snippet cards |
| **Webpage Screenshot Action** | GitHub Marketplace | Auto-capturing fresh UI screenshots in CI on release |

### Creative Widgets & Signature Profile Elements
| Repo / Tool | URL | Use For |
| :--- | :--- | :--- |
| **`devHugoYannt` Custom Radar** | https://github.com/devHugoYannt | Inspiration for self-designed SVG language radar charts (square-root scaled) + moody hero banner + glowing signature kanji sign-off (`愛`) |
| **`kyechan99/capsule-render`** | https://github.com/kyechan99/capsule-render | Dynamic SVG header/footer banners (waves, gradients, custom fonts, animations) |
| **`DenverCoder1/readme-typing-svg`** | https://github.com/DenverCoder1/readme-typing-svg | Animated typing intro lines (roles, taglines, stack) |
| **`Platane/snk`** | https://github.com/Platane/snk | GitHub Actions contribution graph snake animation (light/dark SVGs) |
| **`anuraghazra/github-readme-stats`** | https://github.com/anuraghazra/github-readme-stats | Live GitHub metrics, top languages & streak cards |
| **ASCII / Calligraphic Word Art** | `gitascii.com` / custom SVG | Retro terminal ASCII banners or single-word signature artwork |

---

## 3.5. Personalization & Signature Touch (Proactively Ask the User)

Never make a profile README or personal showcase feel like a sterile template. **Before building**, proactively suggest 1–2 creative signature touches and ask the user:
- **Signature word / symbol:** *"Would you like a meaningful visual sign-off at the bottom (or hero)—for example, one impactful word or character in your preferred language/script (Chinese, Japanese, Tamil, English, etc.) reflecting nature, craft, or a personal trait?"*
- **Visual mood & banner:** Custom atmospheric banner (e.g., moody monochrome landscape, editorial oversized type, architectural linework, or custom monogram).
- **Custom data visual:** Instead of default stats cards only, offer a bespoke auto-updated SVG visual (e.g., square-root scaled language radar chart with timestamp footer via GitHub Actions).
- **Color discipline:** Tie the hero banner, chart strokes, flat contact badges, and bottom signature artwork together with **one intentional accent hue**.

---

## 4. Quality Gate (Before Finishing Any README)

- [ ] Opens with clear pitch + calm badges + **visual preview above the fold**
- [ ] **No identical box-row diagrams** — each diagram uses a distinct visual form suited to its content
- [ ] `.env` / config table present if the project uses environment variables (zero real secrets)
- [ ] Copy-paste Quickstart verified to run locally
- [ ] Testing, linting, deployment/health check, and troubleshooting covered
- [ ] Modular: README stays ≤ 450–500 lines; deep docs linked from `docs/`
- [ ] Humanized voice (`content-humanizer` — no *robust, comprehensive, leverage, delve, seamless, furthermore*)
- [ ] Governance linked (`CONTRIBUTING.md`, `SECURITY.md`, `LICENSE`)
