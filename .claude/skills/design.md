# /design — Experience to Visual Design & Prototyping

## When to Use
- After /spec has produced a PRD
- **Only for UI and Admin/Dashboard tracks** — Backend-only and SDK-only features skip this entirely
- When there are visual components, screens, or flows to design

## Context
Read before starting:
- The PRD from /spec output
- `context/prototypes.md` — **Working prototype URLs** — use these as the source of truth for current UI patterns

## Working Prototypes
If you have working prototypes (listed in `context/prototypes.md`), they serve as the reference for design decisions. Any new design must be consistent with existing patterns.

**Always reference the relevant prototype before designing.** Open the prototype, understand the existing patterns, and design within those patterns. New features should feel like they belong — not like they were bolted on.

## Input
A completed PRD (from /spec) with experience narratives and acceptance criteria.

## When to Skip
If all tracks are Backend-only or SDK-only, this skill is skipped. Proceed directly to /handoff.

## Questions to Ask Before Starting
After reading the PRD and before designing:

1. **Have you reviewed the working prototype?** (confirm which prototype to reference, if any)
2. **Any existing patterns to reuse?** (is there a similar feature already designed that we should follow?)
3. **What's the design priority?** (speed/simplicity vs. polish/delight — is this MVP or flagship feature?)
4. **Any brand or style constraints?** (new design direction, or match existing exactly?)
5. **Platform priorities?** (design for web first? mobile first? both simultaneously?)
6. **What's the State of the Art assessment from /spec?** (if we're "catching up," design can focus on clean execution. If "ahead of market," design should push boundaries on the differentiator)
7. **Any design inspiration?** (reference apps, competitor screenshots, products the team admires for this type of UX?)

## Steps

### 1. Review Existing Prototypes
Before designing anything new:
- Open the relevant working prototype(s) if available
- Document the current patterns:
  - Navigation structure (where things live)
  - Component patterns (toggles, forms, cards, lists)
  - Layout conventions (spacing, grid, responsive behavior)
  - Interaction patterns (how settings are saved, how feedback is shown)
- The new feature must follow these established patterns

### 2. Identify What Needs Design
From the PRD, extract:

**UI Components** (if UI track):
- New components to design
- Existing components to modify
- States: default, hover, active, loading, empty, error, disabled
- Platform variations (mobile vs web if different)

**Admin/Dashboard Screens** (if Admin/Dashboard track):
- New screens or sections — reference current prototype for placement
- Settings flows (multi-step? single page?) — match existing patterns
- States: empty, configured, error
- Connection points: what happens when admin changes a setting?

### 3. Design UI Components
For each component:

**Component Spec:**
- Visual design for all states
- Sizing and spacing
- Typography and color usage
- How it fits within existing UI patterns
- Dark mode / theming considerations

**No-code builder section** (if applicable):
- Toggle placement in builder — where exactly in the current navigation?
- Configuration options UI — match the pattern of existing configs
- Style panel: what properties are exposed (colors, sizes, fonts)
- Live preview behavior: what updates when user changes a setting?

**Platform Considerations:**
- Does this look/behave differently on mobile vs desktop?
- Touch targets for mobile
- Responsive behavior

### 4. Design Admin/Dashboard Screens
For each screen/flow:

**Reference any existing prototype first.** Understand:
- Current navigation structure and where the new feature fits
- Existing component patterns (forms, toggles, tables, cards)
- How settings pages are laid out currently
- How feedback/confirmation is shown

**Screen Design:**
- Layout and information hierarchy — consistent with existing screens
- Navigation: where does this live? (must fit current nav structure)
- Form design: inputs, toggles, dropdowns — reuse existing components
- Feedback: success states, error states, loading — match existing patterns
- Empty states: what does the user see before configuration?

**UX Flow:**
- Step-by-step flow if multi-step
- What happens after saving? (confirmation, redirect, immediate effect)
- Edge cases: what if they disable a feature that's in use?

**Consistency Check:**
- Does this match the prototype's patterns?
- Are we reusing existing components, not inventing new ones?
- Navigation placement matches existing information architecture

### 5. Build/Update Prototypes
If the feature is significant enough:
- Update the relevant working prototype to include the new feature
- This becomes the reference for engineering during /handoff
- For smaller features, mockups/wireframes are sufficient

### 6. Design Review Checklist
Before handing to /handoff, verify:

- [ ] Reviewed existing working prototype for patterns (if available)
- [ ] All states designed (default, loading, empty, error, success)
- [ ] Mobile and desktop considered (if applicable)
- [ ] Dark mode / theming handled
- [ ] Accessibility: contrast, touch targets, screen reader labels
- [ ] Admin/Dashboard flow complete and consistent with existing patterns (if applicable)
- [ ] Experience narratives from /spec are satisfied
- [ ] Working prototype updated (if significant feature)

## Output
Use `templates/design-brief.md` format.

Deliverables:
- UI mockups / design files (Figma, Pencil, or your design tool)
- Component specifications
- Admin/Dashboard screen designs with flow annotations
- Design tokens / assets if new ones are introduced
- Updated working prototype (for significant features)

## State of the Art Assessment
After completing the design, evaluate the visual and UX quality:

```
### Design State of the Art

**Overall:** [Table stakes / Catching up / State of the art / Ahead of market]

**Per surface:**
| Surface | Assessment | Reasoning |
|---------|-----------|-----------|
| UI component | | Does this look/feel better than competitors? |
| Admin/Dashboard UX | | Is the admin experience cleaner? |

**Design differentiator:**
[What about this design is genuinely better than competitors?
Specific interactions, visual quality, simplicity, speed?]

**What would push design ahead:**
[If catching up, what design choices would differentiate us?]
```

This carries forward into /handoff so engineering knows whether they're building a "just match competitors" feature or a "this needs to be exceptional" feature.

## What This Skill Does NOT Do
- Does not design Backend architecture — that's engineering
- Does not design SDK API surfaces — that's in /spec as DX narrative
- Does not create engineering tickets — that's /handoff
- Does not write implementation specs — engineering owns technical design
