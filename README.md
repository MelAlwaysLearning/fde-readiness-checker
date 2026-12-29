# AI Corp Readiness

**AI Corp Readiness** is a free, self-contained web assessment from [MelCole AI Ed](https://melcoleaied.com). It helps corporate leaders and operations managers measure how ready their organization is to adopt AI teams — and names the single biggest gap to close first.

**Live:** open `index.html` in any browser, or via GitHub Pages for this repo.

## Who it's for

- Executives, directors, and ops managers evaluating AI adoption for their organization
- Team leads who suspect AI could help but don't know where their organization actually stands
- Anyone who has bought AI tools and watched adoption stall — and wants to know why

## What it measures

12 questions across 4 dimensions (3 questions each):

| Dimension | What it covers |
|---|---|
| **Leadership & Strategy** | Clarity of AI strategy, funding and prioritization, how success is measured |
| **Workflows & Time** | Whether the team knows where time goes, how much work is manual repetition, how process changes get captured |
| **Data & Systems** | Where working knowledge lives, how connected the core tools are, whether data is clean enough for AI to use |
| **Team & Skills** | Current AI skills, who owns AI in the organization, the team's appetite for change |

## How scoring works

- Each question has 4 answer options, scored **0–3** from least ready to most ready.
- Each dimension scores **0–9**; the total score is **out of 48**.
- The total maps to one of three readiness levels:
  - **0–16 — Getting Started:** the basics aren't in place yet; start with one mapped, repetitive workflow.
  - **17–32 — Building Momentum:** real foundations exist; one structural gap (ownership, playbooks, or a single source of truth) is usually what's stalling scale.
  - **33–48 — Ready to Scale:** strategy, structure, and skills are in place to expand AI teams beyond pilots, with discipline.
- The results screen also shows per-dimension bars and calls out the **lowest-scoring dimension** as the biggest gap, with a concrete first step for closing it.

Results are shown immediately in the browser. There is no form and no data is collected or sent anywhere — the assessment runs entirely on the visitor's device.

## Why it exists

MelCole AI Ed teaches non-coders — including corporate teams — to build their own AI teams. The proof behind this checker comes from Mel's own corporate role, where she did the work of five people solo for years before building an AI team around the work:

- Checking 32 requests took **160 minutes by hand — five minutes each**. An AI-assisted script does it in **2 seconds** — human in the loop.
- Setting up a kickoff call took about **30 minutes**. It's now automated to **a fraction of a second**.

Those results came from readiness — clear workflows, organized systems, and a person directing the team — not from buying a tool. This checker shows an organization where it stands on exactly that.

## Run it

- **Simplest:** download or clone this repo and open `index.html` in a browser. It works offline; everything (styles, logic, content) is in the single file.
- **GitHub Pages:** enable Pages for this repo (Settings → Pages → deploy from `main`, root) and the checker is live at `https://melalwayslearning.github.io/fde-readiness-checker/`.
- **Any static host:** upload `index.html` (and `logo.png`) anywhere static files are served.

No build step, no dependencies, no server required.

## Files

| File | Purpose |
|---|---|
| `index.html` | The complete assessment app (single file, inline CSS/JS) |
| `logo.png` | The MelCole AI Ed circle logo shown in the header |
| `README.md` | This file |
| `LICENSE` | MIT License |

## Next steps after the checker

The results screen points to [melcoleaied.com](https://melcoleaied.com), where visitors can:

- **Get the free AI Team Engine Setup Guide** — the Obsidian Second Brain + GitHub system MelCole AI Ed teaches, so your setup is yours and backed up twice.
- **Book a Build Session** — a live session to set up your team's first AI workflows.

## License

MIT License — Copyright (c) 2026 Melodie Cole LLC. See [LICENSE](LICENSE).

---

*AI Corp Readiness is a MelCole AI Ed tool · Melodie Cole LLC*
