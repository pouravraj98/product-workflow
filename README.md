# Product Workflow

A structured product workflow built as [Claude Code](https://claude.com/claude-code) skills. Takes features from request to engineering handoff with a problem-first, experience-focused approach.

## Why This Exists

Most product workflows jump from "client asked for X" to "build X" without asking "what's the real problem?" This workflow adds structured thinking at each phase — prioritization against company initiatives, problem reframing, experience-first specs, and state of the art assessment.

Built for SDK/API/platform companies but adaptable to any product team.

## The Workflow

```
/prioritize → /decode → /spec → /design → /handoff
```

| Skill | What it does | Output |
|---|---|---|
| `/prioritize` | Ranks feature request backlog per product against company initiatives | Ranked list per product with reasoning |
| `/decode` | Reframes feature request into real problem, assigns tracks | Problem brief |
| `/spec` | Writes PRD with experience narratives, competitor analysis, acceptance criteria | PRD document |
| `/design` | Creates visual designs for UI components and admin screens | Design brief + mockups |
| `/handoff` | Packages everything into engineering-ready issues | Issues per track with context |

## Key Features

- **Initiative-driven prioritization** — Features scored against company goals, not just vote counts
- **Problem reframing** — Decodes what clients actually need vs. what they asked for
- **Experience-first specs** — PRDs describe what it should feel like, not just what to build
- **Multi-track support** — Handles features that span Backend, SDK, UI, Admin surfaces
- **Competitor analysis** — Built into every spec
- **State of the Art assessment** — Every output evaluates: are we catching up or leading?
- **Questions before work** — Each skill gathers context before producing output
- **Docs as deliverable** — Engineering writes docs, product flags what's needed

## Getting Started

### 1. Clone this repo

```bash
git clone <repo-url> product-workflow
cd product-workflow
```

### 2. Fill in your context

The `context/` folder has placeholder files. Fill these in with your org's specifics:

| File | What to add |
|---|---|
| `context/product.md` | Your product surfaces and architecture |
| `context/segments.md` | Your customer segments |
| `context/platforms.md` | Your platform/SDK matrix |
| `context/initiatives.md` | Your company goals (update quarterly) |
| `context/competitive.md` | Your competitive landscape |
| `context/prototypes.md` | Links to working prototypes (if any) |

### 3. Create a workspace

```bash
mkdir -p workspace/2026-Q1/{your-product-1,your-product-2}
```

### 4. Run Claude Code from the project directory

```bash
cd product-workflow
claude
```

The skills will be available as `/prioritize`, `/decode`, `/spec`, `/design`, `/handoff`.

### 5. Start with /prioritize

```
/prioritize [your-product]
```

## Project Structure

```
product-workflow/
├── .claude/
│   └── skills/            # Claude Code slash commands
│       ├── prioritize.md  # Rank backlog per product
│       ├── decode.md      # Request → real problem
│       ├── spec.md        # Problem → PRD
│       ├── design.md      # PRD → visual design
│       └── handoff.md     # Everything → engineering issues
├── context/               # Org-specific knowledge (customize these)
│   ├── product.md         # Product surfaces & architecture
│   ├── segments.md        # Customer segments
│   ├── platforms.md       # Platform matrix
│   ├── initiatives.md     # Company goals & initiatives
│   ├── competitive.md     # Competitor landscape
│   └── prototypes.md      # Working prototype URLs
├── templates/             # Output format templates
│   ├── problem-brief.md   # /decode output
│   ├── prd.md             # /spec output
│   ├── design-brief.md    # /design output
│   └── handoff-checklist.md # /handoff output
├── examples/              # Real examples (add as you use)
├── workspace/             # Active feature work (create per quarter)
├── CLAUDE.md              # Claude Code project config
└── README.md              # This file
```

## Customizing for Your Org

### Tracks
The default tracks are Backend, SDK, UI, Admin/Dashboard. Modify these in the skill files to match your product surfaces.

### Products
If you have multiple product lines, update the product list in `/prioritize` and `context/product.md`.

### Scoring
The prioritization scoring (initiative alignment, demand, competitive pressure) can be adjusted in `.claude/commands/prioritize.md`.

### Templates
Modify `templates/` to match your team's PRD format, design brief format, etc.

## Designed For

- **SDK/API companies** — Multi-platform, developer-facing products
- **Platform companies** — Products with multiple surfaces (API + UI + Admin)
- **B2B SaaS** — Client-driven feature requests, enterprise requirements

But the core workflow (prioritize → decode → spec → design → handoff) works for any product team.

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI
- Optional: [Linear](https://linear.app) for issue management (skills reference Linear but can be adapted)
