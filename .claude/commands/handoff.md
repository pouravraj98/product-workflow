# /handoff — Spec & Design to Engineering-Ready Package

## When to Use
- After /spec is complete (for Backend-only or SDK-only features)
- After /design is complete (for UI and Admin/Dashboard features)
- When product is ready to hand work to engineering

## Context
Read the PRD from /spec and design deliverables from /design.
Read `context/platforms.md` for platform matrix.
Read `context/prototypes.md` for working prototype links to include in issues.

## Input
- Completed PRD (from /spec)
- Design deliverables (from /design) — if applicable
- Track assignments (from /decode)

## Questions to Ask Before Starting
After reading the PRD and design deliverables:

1. **Are all tracks confirmed?** (did anything change during /spec or /design that shifts the track assignment?)
2. **Platform scope confirmed?** (all platforms, or a subset? — affects how many issues to create)
3. **Any phased release plan?** (ship backend + admin first, SDK + UI later? Or all at once?)
4. **Who should be notified?** (are there specific engineering leads per track to tag on issues?)
5. **Any dependencies on other in-progress work?** (is another feature blocking this, or does this block something else?)
6. **Breaking changes confirmed?** (from /spec — any migration concerns engineering should know about from day 1?)
7. **What's the State of the Art assessment?** (if "ahead of market," engineering needs to know this is a flagship feature that needs extra care, not just another ticket)

## Steps

### 1. Create Issues Per Track
For each assigned track, create issues in your project management tool:

**Backend Track:**
- Parent issue for the backend work
- Sub-issues as needed:
  - New API endpoints
  - New service/capability
  - Database/schema changes
  - Infrastructure changes
- Each issue includes:
  - Problem context (from /decode brief — the WHY)
  - Backend experience narrative (from /spec — what the backend enables)
  - Acceptance criteria
  - What depends on this (which other tracks are blocked by backend)

*For backend-only features, backend + admin issues may be the entire handoff.*

**SDK/API Track:**
- One parent issue for the feature
- Sub-issues per platform if behavior differs (reference `context/platforms.md`)
- Each issue includes:
  - Problem context (from /decode brief — the WHY)
  - DX experience narrative (from /spec — what it should feel like)
  - Acceptance criteria (experience-based from /spec)
  - Platform-specific notes if any

**UI Components Track:**
- Parent issue for the UI feature
- Sub-issues:
  - Component implementation (per platform if needed)
  - No-code builder integration (if applicable)
- Each issue includes:
  - UX experience narrative
  - Design specs and mockups (from /design)
  - Acceptance criteria
  - Link to working prototype if updated during /design

**Admin/Dashboard Track:**
- Parent issue for the admin/dashboard feature
- Sub-issues as needed:
  - Frontend (screens, forms, flows)
- Each issue includes:
  - Admin UX flow
  - Screen designs (from /design)
  - Link to working prototype for reference patterns
  - Connection to Backend/SDK behavior
  - Acceptance criteria

### 2. Link Cross-Track Dependencies
For combo features:
- Link related issues across tracks
- Document the implementation order:
  ```
  Backend issues → SDK issues → UI issues → Admin/Dashboard issues
  ```
  (Admin/Dashboard can sometimes ship right after Backend, without waiting for SDK)
- Flag blocking relationships: "SDK depends on Backend shipping first"
- Mark blocking relationships in your project management tool

### 3. Attach Docs Checklist
Every engineering issue includes a docs section:

```
## Documentation Required
- [ ] Integration guide: [brief description of what to cover]
- [ ] API reference: [new methods/events to document]
- [ ] Migration guide: [if breaking changes — what developers need to change]
- [ ] UI component docs: [component name, props, customization]
- [ ] Admin/Dashboard help text: [tooltips, help sections]
- [ ] Sample app: [which sample apps need updates, what to show]
- Platforms: [list of platforms needing docs]

Docs are part of Definition of Done. Issue cannot be closed without docs.
```

### 4. Flag Breaking Changes
If this feature changes existing behavior:
- [ ] List what breaks and for whom
- [ ] Scope of impact (how many apps/developers affected)
- [ ] Required migration steps
- [ ] Version bump decision: minor or major?
- [ ] Deprecation timeline if phasing out old behavior

### 5. Attach Context Bundle
Each parent issue gets a context section so engineers understand the full picture:

```
## Context
**Problem:** [One-line from /decode]
**Who:** [Segment and client info]
**Tracks:** [Backend / SDK / UI / Admin]
**State of the Art:** [Table stakes / Catching up / State of the art / Ahead of market]
**PRD:** [Link to document]
**Design:** [Link to design files]
**Prototype:** [Link to working prototype, if relevant]

## Why This Matters
[2-3 sentences from the problem brief explaining why we're building this]

## Quality Bar
[From State of the Art assessment — is this a "just ship it cleanly"
feature or a "this needs to be exceptional" feature? What specifically
should engineering pay extra attention to?]
```

### 6. Handoff Review Checklist
Before handing to engineering:

- [ ] All tracks have parent + sub-issues created
- [ ] Backend issues created (Backend is almost always involved)
- [ ] Cross-track dependencies linked and blocking relationships set
- [ ] Each issue has problem context (WHY, not just WHAT)
- [ ] Acceptance criteria are experience-based
- [ ] Docs checklist attached to every issue
- [ ] Design files linked (if UI or Admin/Dashboard track)
- [ ] Working prototype linked (if relevant)
- [ ] Breaking changes flagged (if any)
- [ ] Platform scope is clear (which platforms)
- [ ] PRD linked as document

## Output
Use `templates/handoff-checklist.md` to verify completeness.

Deliverables:
- Issues in project management tool (parent + sub-issues per track)
- Cross-track links with blocking relationships
- Context bundle on each parent issue
- Docs checklist on each issue

## What This Skill Does NOT Do
- Does not write technical design — engineering decides HOW to build
- Does not estimate — engineering sizes their own work
- Does not write documentation — engineering writes docs using the checklist as guide
- Does not assign to specific engineers — engineering team assigns internally
