# /spec — Problem to PRD

## When to Use
- After /decode has produced a problem brief
- The problem is understood, tracks are assigned, and we're committing to build

## Context
Read before starting:
- The problem brief from /decode (this is your primary input)
- `context/product.md` — Product surfaces and architecture
- `context/platforms.md` — Platform matrix (if SDK or UI track)
- `context/competitive.md` — Competitive landscape
- `context/prototypes.md` — Working prototype URLs for reference (if applicable)

## Input
A completed problem brief (from /decode) with:
- Product, source, initiative alignment, size signal
- Problem statement, who's affected, workarounds
- Track assignments

## Questions to Ask Before Starting
After reading the problem brief, ask these before writing the PRD:

1. **Is the problem statement accurate?** (confirm the reframing from /decode is correct)
2. **Any additional context on the current state?** (what exactly exists today — partial capability, workarounds in production, previous attempts)
3. **What's the desired scope?** (full solution or MVP? all platforms or start with one?)
4. **Are there constraints we should know about?** (timeline pressures, technical constraints mentioned by eng, budget for third-party services)
5. **Who are the reference competitors?** (which competitors should we analyze? Check `context/competitive.md` and ask if there are others)
6. **What does "great" look like?** (any reference products, apps, or experiences the team admires for this type of feature — even outside your domain?)
7. **Admin/Dashboard specifics:** (if relevant) Where should this live in the admin panel? Any preferences on UX flow?
8. **Anything from /decode's State of the Art assessment to challenge?** (do we agree with "catching up" or do we think we can push to "ahead of market"?)

*These questions shape the PRD. Getting clear answers upfront prevents rewrites.*

## Steps

### 1. Carry Forward from /decode
Pull directly from the problem brief. Don't rewrite:
- **Product:** Which product line
- **Problem statement:** The reframed problem
- **Initiative:** Which initiative and alignment level
- **Size:** Small / Medium / Large / Extra Large
- **Tracks:** Which surfaces are involved

### 2. What Exists Today
Before describing the future experience, document the current state:
- **Current capability:** What does the product offer today in this area? (might be nothing, might be partial)
- **Current developer experience:** If a developer tries to do this today, what happens?
- **Current end-user experience:** What does the end-user see today?
- **Current workarounds:** What are clients doing to get around this? (from /decode brief)

This grounds the PRD — the spec is the gap between "today" and "desired."

### 3. Competitor Analysis
Research how competitors handle this same problem. Reference `context/competitive.md` and search online if needed.

For each relevant competitor:
- **Do they have this?** Yes / No / Partial
- **How does it work?** — Brief description of their approach
- **DX comparison:** How does their developer integration experience compare? (simpler, harder, similar)
- **UX comparison:** How does their end-user experience compare?
- **What do they do well?** — What should we learn from
- **Where are they weak?** — Where we can do better

This is not about copying competitors. It's about:
- Understanding the baseline expectation developers already have
- Identifying opportunities to differentiate
- Avoiding known pitfalls they've already hit
- Setting the bar: match where needed, exceed where possible

### 4. Experience Narratives
For each assigned track, describe **what the experience should feel like** — not how it's built.

**If Backend track:**
Backend is the foundation. Describe what the backend enables — not how it's architected (that's engineering's job).

> "The backend provides [capability]. When a developer/admin [does action],
> the backend [processes/stores/returns what]. This happens within [timeframe]."

Cover:
- What does the backend enable that doesn't exist today?
- What's the expected behavior from the consumer's perspective (SDK or Dashboard)?
- If backend-only (no SDK/UI changes): what's the complete experience? Who interacts with it and how?
- Performance expectations: real-time? near-real-time? batch?

*For backend-only features (like role-based permissions), this may be the primary narrative alongside Admin/Dashboard.*

**If SDK/API track — Developer Experience (DX):**

Write a narrative covering:
- **First encounter:** Developer reads docs, understands what this feature does
- **Integration:** Developer adds this to their app — what does the code look like? (pseudo-code, not API spec)
- **Happy path:** Feature is working. What happens from the developer's perspective?
- **Edge cases:** What happens when things go wrong? (network failure, unsupported config, etc.)
- **Platform differences:** Same experience across all platforms, or platform-specific behavior?

Format:
> "A developer reads our docs and learns that [feature] enables [capability].
> They add [config/method] to their existing setup. Within [timeframe],
> [capability] is working in their app. When [edge case], [graceful behavior]."

**If UI Components track — Developer Experience + End-User Experience:**

DX narrative:
> "A developer enables [feature] by [action]. They can customize [aspects].
> The component handles [edge cases] automatically."

UX narrative:
> "An end-user opens the app, sees [what], interacts with [what],
> and [outcome]. It feels [fast/smooth/natural]."

If you have a no-code builder tool wrapping your UI components, include a builder section:
> "A no-code user opens the builder, finds [feature] in [section],
> toggles it on, configures [options], adjusts [styling], and sees
> the preview update immediately."

Reference `context/prototypes.md` for any working prototypes of the builder.

**If Admin/Dashboard track — Admin Experience:**

Reference `context/prototypes.md` for existing dashboard prototypes and navigation patterns.

> "An admin opens the dashboard, navigates to [section],
> sees [current state], configures [settings], and [outcome].
> The setting takes effect [immediately/after save/on next client init]."

Cover:
- Where does this live in dashboard navigation? (reference existing patterns)
- What's the settings flow? (single page or multi-step)
- What happens when enabled vs disabled?
- How does this connect to SDK/UI behavior?
- What does the admin see in terms of feedback? (success, error, loading)

### 5. Platform Scope
Reference `context/platforms.md` and specify which platforms are in scope:

| Platform | In Scope? | Notes |
|---|---|---|
| [Platform 1] | Y/N | Any platform-specific considerations |
| [Platform 2] | Y/N | |
| [Platform 3] | Y/N | |

If behavior differs across platforms, document the differences.

### 6. Acceptance Criteria (Per Track)
Write acceptance criteria as experiences, not technical checkboxes. Separate by track.

**Backend acceptance criteria:**
> "When an admin changes [setting] in the dashboard, the backend
> processes and applies it within [timeframe]"

> "The system handles [scale/volume] without degradation"

**SDK/API acceptance criteria:**
> "A developer with no prior experience can enable [feature]
> in their test app within [timeframe] using only our docs"

**UI Components acceptance criteria:**
> "An end-user sees [feature] respond within [timeframe] with no
> visible loading state"

**Admin/Dashboard acceptance criteria:**
> "An admin can [configure/enable feature] in the dashboard and see
> the change reflected in the client within [timeframe]"

**Don't write:**
> ~~"API returns 200 status code"~~
> ~~"Database stores value in UTF-8"~~

### 7. Cross-Track Dependencies
If this is a combo feature, map how tracks connect:

```
Backend: API/service ready
    → Admin/Dashboard toggle ON (admin enables feature)
        → SDK config updated (client picks up setting)
            → UI component renders feature
```

Document:
- What depends on what?
- What's the order of implementation? (usually: Backend → SDK → UI → Admin/Dashboard, but Dashboard can sometimes ship with just Backend)
- What breaks if one track ships without another?
- Can any track ship independently as a partial release?

### 8. Docs Flags
Product doesn't write docs but flags what's needed and what each doc should cover:

- [ ] **Integration guide:** [Key scenarios to document]
- [ ] **API reference:** [New methods/events to document]
- [ ] **Migration guide:** [What existing developers need to change, if breaking]
- [ ] **UI component docs:** [Component name, key props, customization points]
- [ ] **Admin/Dashboard help text:** [Tooltips, help sections, what needs explanation]
- [ ] **Sample app updates:** [Which sample apps, what to demonstrate]
- [ ] **Platforms:** [Which platforms need docs]

### 9. Scope and Non-Goals
Explicitly state:
- **In scope:** What we're building in this cycle
- **Not in scope:** What we're deliberately NOT building (and why)
- **Future consideration:** Things we might do later but not now

## Output
Use `templates/prd.md` format. Create as a document in your project management tool linked to the relevant issues.

The final PRD should follow this structure:

```
## PRD: [Feature Name]

**Product:** [Product name]
**Initiative:** [Which initiative] ([Direct/Supporting/None])
**Size:** [Small/Medium/Large/XL] — [one-line reason]
**Tracks:** [Backend / SDK / UI / Admin]

---

### Problem
[Problem statement from /decode — 1-2 sentences]

### Current State
- **What exists today:** [Current capability in this area]
- **Developer experience today:** [What a developer faces]
- **End-user experience today:** [What end-users see] (if applicable)
- **Workarounds:** [What clients do today]

### Competitor Analysis

| Competitor | Has this? | Approach | DX | UX |
|---|---|---|---|---|
| [Competitor 1] | | | | |
| [Competitor 2] | | | | |
| [Competitor 3] | | | | |

**What they do well:** [Learn from]
**Where they're weak:** [Opportunity to differentiate]
**Our bar:** [Match X, exceed on Y]

### Experience: Backend
[What the backend enables, expected behavior, performance expectations]
*For backend-only features, this is the primary narrative.*

### Experience: SDK/API
[DX narrative — first encounter, integration, happy path, edge cases]

### Experience: UI Components
**Developer:**
[DX narrative — how they enable and customize]

**End-user:**
[UX narrative — what the person using the app sees and feels]

### Experience: Admin/Dashboard
[Admin narrative — navigation, settings flow, feedback, connection to SDK]

### Platform Scope
| Platform | In Scope? | Notes |
|---|---|---|
| [Platform 1] | | |
| [Platform 2] | | |

### Acceptance Criteria

**Backend:**
- [ ] [Experience-based criterion]
- [ ] [Experience-based criterion]

**SDK/API:**
- [ ] [Experience-based criterion]
- [ ] [Experience-based criterion]

**UI Components:**
- [ ] [Experience-based criterion]
- [ ] [Experience-based criterion]

**Admin/Dashboard:**
- [ ] [Experience-based criterion]
- [ ] [Experience-based criterion]

### Cross-Track Dependencies
[Dependency map and implementation order]

### Documentation Required
- [ ] Integration guide: [what to cover]
- [ ] API reference: [new methods/events]
- [ ] Migration guide: [if breaking changes]
- [ ] UI component docs: [components]
- [ ] Admin/Dashboard help: [tooltips/sections]
- [ ] Sample apps: [which ones, what to show]
- [ ] Platforms: [list]

### Scope
**In scope:**
- [What we're building]

**Not in scope:**
- [What we're not building and why]

**Future consideration:**
- [What we might do later]

### State of the Art Assessment

**Overall:** [Table stakes / Catching up / State of the art / Ahead of market]

**Per dimension:**
| Dimension | Assessment | Reasoning |
|-----------|-----------|-----------|
| DX (developer experience) | | How does our planned DX compare to best-in-class? |
| UX (end-user experience) | | How does our planned UX compare? |
| Feature completeness | | Are we shipping more, less, or same as competitors? |
| Unique differentiator | | What do we do that nobody else does? |

**What makes this state of the art (or not):**
[Honest assessment — are we just matching competitors, or are we
genuinely doing something better? What specifically sets us apart?]

**What would push this ahead of market:**
[If we're not ahead, what would it take? This informs future
consideration and may change scope decisions.]
```

*Only include track sections that are assigned. If SDK-only, skip UI/Admin sections.*

## State of the Art Assessment (Detail)
After completing the PRD, evaluate the solution honestly:

**Categories:**
- **Table stakes** — Every competitor has this. We're just filling a gap. No differentiation.
- **Catching up** — Competitors do this better. Our v1 is behind their current state.
- **State of the art** — On par with the best. Competitive parity with market leaders.
- **Ahead of market** — We're doing something no one else does, or doing it significantly better.

**How to assess:**
- Compare the experience narratives you wrote against competitor analysis
- Look at DX, UX, and feature completeness separately — you might be ahead on DX but catching up on UX
- Be honest. "Catching up" is fine when the feature is table stakes. But if we're building something new, we should aim for "ahead."
- The "what would push this ahead" question is the most important — it might change what you put in scope vs. future consideration

## What This Skill Does NOT Do
- Does not design UI screens — that's /design
- Does not write technical architecture — that's engineering
- Does not write documentation — engineering writes docs, this flags what's needed and what to cover
- Does not create issues — that's /handoff
