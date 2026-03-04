# Product Workflow

## What This Is
A structured product workflow built as Claude Code skills. Takes features from request to engineering handoff with a problem-first approach.

## Product Workflow Skills
These skills run in sequence. Each produces artifacts the next one consumes.

```
/prioritize → /decode → /spec → /design → /handoff
```

### Entry Points
- **Top-down (executive/client-driven):** Skip /prioritize, go straight to /decode
- **Bottom-up (feature request board):** Start with /prioritize to rank the backlog

### Track Assignment
After /decode, features are assigned to one or more tracks. Customize these tracks for your product:
- **Backend track** — Server-side work. Always a consideration.
- **SDK/API track** — Client-side or API changes
- **UI track** — Component or screen design
- **Admin/Dashboard track** — Internal management UI
- **Combo** — Multiple tracks for a single feature

### Locations
- Skills: `.claude/commands/` directory (Claude Code slash commands)
- Context files: `context/` directory (org-specific — customize these)
- Output templates: `templates/` directory
- Real examples: `examples/` directory
- Active work: `workspace/` directory (create when you start using)

## Org Context Files
Skills reference these for org-specific knowledge. **You must fill these in:**
- `context/product.md` — Your product surfaces and architecture
- `context/segments.md` — Your customer segments
- `context/platforms.md` — Your platform matrix
- `context/initiatives.md` — Your company goals and initiatives
- `context/competitive.md` — Your competitive landscape
- `context/prototypes.md` — Links to your working prototypes (if any)

## Key Principles
1. **Problem-first, not feature-first** — Always decode the real problem before spec'ing a solution
2. **Initiative-driven prioritization** — Company initiatives are the primary lens, not just demand
3. **Two-layer experience** — Features have both a developer/admin experience and an end-user experience
4. **Questions before work** — Each skill asks clarifying questions before producing output
5. **State of the Art assessment** — Every output evaluates whether you're catching up or leading
6. **Docs are a deliverable** — Engineering writes docs, product flags what's needed
7. **Cross-track dependencies are explicit** — When a feature touches multiple surfaces, connections are documented
