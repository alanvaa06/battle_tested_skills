<div align="center">

# battle_tested_skills

**Open-source Claude Code skills for the CFA and quant community, extracted from patterns proven in production research work**

![Skills](https://img.shields.io/badge/skills-10-d97757)
![Claude Code](https://img.shields.io/badge/for-Claude%20Code-d97757)
![Install](https://img.shields.io/badge/install-bash%20%7C%20PowerShell-4a5568)

[Skills](#skills) · [Install](#install) · [Skill anatomy](#skill-anatomy) · [Contributing](#contributing)

| 4 | 3 | 3 |
| :---: | :---: | :---: |
| research and investing | engineering standards | project tooling |

</div>

---

Open-source [Claude Code](https://claude.com/claude-code) skills for the
**CFA / quant community**: battle-tested helpers for investment research,
strategy stress-testing, and disciplined agentic engineering. Each skill is
self-contained: clone it, drop it into your Claude Code `skills/` directory,
and go.

```mermaid
flowchart LR
    repo["battle_tested_skills<br/>folders with a SKILL.md"] -->|"install.sh / install.ps1"| dir["Claude Code<br/>skills directory"]
    dir -->|"new session"| claude["Claude Code"]
    claude -->|"matches the description"| skill["Skill fires<br/>e.g. 'roast my thesis'"]
```

## Skills

### Research and investing

| Skill | What it does | Audience |
|---|---|---|
| [`roast-me`](roast-me/) | Coach-mode Socratic challenger that stress-tests an investment thesis, signal logic, backtest, or config. Runs a required quant-guardrail checklist (lookahead, survivorship, leakage, costs, overfitting) and ends with a written red-flag summary plus prioritized next moves. | CFA charterholders, quants, engineers |
| [`quant-research-standards`](quant-research-standards/) | Methodology rules applied while quant research code is written, each with a mechanical check: availability dates and look-ahead (truncation and perturbation tests), missing returns that are not zero, weight drift and turnover, annualization that follows the data grid, significance tests calibrated under the null, overlap and multiple testing, reproducible results. Vendor-data rules (verify ids live, field semantics, vintages, retries) and the statistics formulas (PSR, deflated Sharpe, Carino linking) load on demand. Standing rules, where `roast-me` is the conversation. | CFA charterholders, quants |
| [`excel-standards`](excel-standards/) | Financial-model discipline, CFI-based: inputs/calcs/outputs separation, blue/black/green font convention, one formula per row, balance-sheet and cash-flow tie-outs, scenario switches, sensitivities. Fires on any `.xlsx` model work; pairs with the `xlsx` skill, which does the file mechanics. | CFA charterholders, analysts, quants |
| [`equity-review`](equity-review/) | Monthly global and Mexican equity market review: one investment-grade paragraph per scope (Global, Mexico, or a sector note) in English or Spanish. Researches from primary sources first, keeps a figures table with a fixed return basis (price return in local currency; MSCI in USD), cross-checks headline figures against independent sources, marks its own inferences as interpretation, and ends with a one-line-per-figure sources block. | CFA charterholders, strategists, wealth managers |

### Engineering standards

| Skill | What it does | Audience |
|---|---|---|
| [`python-standards`](python-standards/) | Python coding bar scaled to the code: library, unattended script, or notebook. Rules for any code (exceptions and warnings, NaN, explicit dates and paths, explicit text encodings, which interpreter and package copy actually runs, PASS/FAIL checks); for libraries, enums, frozen dataclasses, Protocols, dependency injection, composition, mandatory type hints, pytest with at least one test on the real path, plus Hypothesis and mutation testing; pandas and notebook rules load only when they apply. Fires on any Python work. | Engineers, quants |
| [`windows-shell-standards`](windows-shell-standards/) | Shell work on Windows, where one line means different things in Windows PowerShell 5.1, PowerShell 7, Git Bash and cmd: identify the executing shell, ASCII-only console output, explicit UTF-8 reads and writes, BOMs and line endings, stray carriage returns in values, exit codes, stopping processes by PID, `MAX_PATH`, replacing a folder without losing the old copy, hooks. `.bat` rules load on demand. | Anyone running Claude Code on Windows |
| [`next-motion-standards`](next-motion-standards/) | Integration failures of Next.js App Router + Tailwind v4 + GSAP + Lenis, and how to prove motion works: one process per `.next`, env inlining, custom CSS inside cascade layers, one owner per animated transform, ScrollTrigger / SplitText / Lenis traps, reduced-motion fallbacks, and a check that the browser is actually painting before an animation is called broken. Not an API tutorial. | Frontend engineers, landing-page builders |

### Project tooling

| Skill | What it does | Audience |
|---|---|---|
| [`scaffold`](scaffold/) | Verifies or creates a project's context system — `docs/context/` working memory (memory, lessons, todo, results, session log), a `CLAUDE.md` that reads it on demand, size caps enforced by a hook plus `/compact-context`, state-capture hooks, and the companion standards skills its stack calls for (a Python repo gets `python-standards`, a Next.js one `next-motion-standards`, and so on). Idempotent. | Anyone building with Claude Code |
| [`map-project-architecture`](map-project-architecture/) | Maps a Python or TypeScript repo into one evidence-backed HTML architecture page — import layers, contracts, storage, external connections, user flow, infra. Every claim carries a `file:line` from `scripts/inventory.py`; a lens with no evidence says so instead of guessing. Published as an Artifact. | Engineers onboarding onto a codebase |
| [`color-palette`](color-palette/) | Builds a self-contained, live-editable design-system editor at `docs/business/brand/color-palette.html` — palette, type, buttons, charts, 10 slide templates, plus a derived dark theme — with WCAG contrast measured on every decision. `scripts/build.py` derives scales from four colors (paper, ink, accent, signal) and prints the same contrast audit the editor exports (runs the editor's engine with node; partial check without it); the editor exports CSS, a full `DESIGN.md`, YAML, JSON and a reference HTML. Skill text is in Spanish. | Founders, designers, anyone shipping a brand or deck |

## Install

Clone the repo, then run the installer. It copies every skill folder (any
folder with a `SKILL.md`) into your Claude Code skills directory.

```bash
git clone https://github.com/alanvaa06/battle_tested_skills.git
cd battle_tested_skills
```

**macOS / Linux**

```bash
./install.sh                 # → ~/.claude/skills (personal, all projects)
./install.sh .claude/skills  # → into the current project's skills dir
```

**Windows (PowerShell)**

```powershell
./install.ps1                 # → ~\.claude\skills (personal, all projects)
./install.ps1 .claude\skills  # → into the current project's skills dir
```

Restart Claude Code (or start a new session) so it picks up the new skill.
Claude discovers it from `SKILL.md` and triggers it from the `description` —
e.g. say *"roast my thesis"* to fire `roast-me`.

### Manual install (one skill)

```bash
cp -r roast-me ~/.claude/skills/roast-me      # personal
cp -r roast-me .claude/skills/roast-me        # per-project
```

### scaffold and map-project-architecture

Both are regular skills with a `SKILL.md`, so the installers pick them up.
`scaffold` ships its project files under `scaffold/templates/` and copies them
into a project when invoked (its companion skills, the five `*-standards`
folders, are top-level skills here, installed by the same installer; scaffold
requires only the ones a project's stack uses); `map-project-architecture` ships its inventory
scripts and tests under `map-project-architecture/scripts/`.

## Skill anatomy

```
<skill-name>/
├── SKILL.md          # name + description frontmatter, then instructions
├── references/       # optional deeper material loaded on demand
├── templates/        # optional files the skill copies into a project
└── scripts/          # optional helper scripts the skill runs
```

## Contributing

This is a community container — PRs adding or improving skills are welcome.
Keep each skill self-contained, give it a clear trigger `description`, and add
a row to the matching Skills table above.

> [!NOTE]
> Nothing here is investment advice.

---

<div align="center">

Built by **Alan Vazquez, CFA** ([@alanvaa06](https://github.com/alanvaa06))

</div>
