# /decode — From Request to Real Problem

## When to Use
- A feature request has been prioritized (output of /prioritize)
- An executive or key client has decided we're pursuing something
- A client escalation needs to be understood before jumping to solution
- Any time before writing a PRD

## Context
Read before starting:
- `context/initiatives.md` — To check if this aligns with current initiatives
- `context/product.md` — To understand your product surfaces

## Where Feature Requests Live
Feature requests should be in a dedicated project or board in your project management tool, labeled by product.

## Input
Either:
- A prioritized item from `/prioritize` (product already known, cluster already formed)
- A raw request from exec/client (product and context need to be figured out here)

## Questions to Ask Before Starting
Before decoding, gather context that isn't in the raw request:

1. **What exactly was the original request?** (exact words, not paraphrased)
2. **Who asked for this and why?** (client name, deal context, urgency)
3. **What are they trying to build?** (the app/product the client is building — helps understand the real use case)
4. **Have we heard this before from other clients?** (or is this the first time)
5. **Is there any internal context?** (previous discussions, past decisions to park this, technical concerns raised before)
6. **What's the urgency?** (blocking a deal, renewal at risk, just a nice-to-have)

*If this came from /prioritize, some answers are already in the cluster. Verify and fill gaps.*

## Steps

### 1. Capture the Raw Request
Document exactly what was asked:
- **Client name** and segment (if client-driven)
- **Product:** Which product line this relates to
- **Source:** How it came in — support ticket, sales call, feature board, exec decision, /prioritize output
- **Raw request:** Their exact words — don't paraphrase yet
- **Urgency context:** Is this blocking a deal? Renewal at risk? Exec mandate?

### 2. Search for Patterns
Search your project management tool for related requests:
- Similar feature requests (different wording, same problem)
- Related support tickets
- Past discussions or decisions about this area

Document:
- How many clients have asked for something similar?
- Which segments are they in?
- When did these requests start appearing?
- Any previous attempts or decisions about this? (was this considered before and parked?)

*If this came from /prioritize, the cluster is already formed — verify it and add any new requests found.*

### 3. Reframe: Feature → Problem
The client asked for a feature. What's the actual problem?

Ask:
- **What is the client trying to achieve?** (not what they asked for)
- **Who is affected and how?**
  - The developer/user integrating your product — what can't they do?
  - Their end-user — what's the experience gap? (if applicable — some features have no end-user impact)
- **What do they do today as a workaround?** (custom code, another vendor, manual process, nothing)
- **What breaks or hurts if we don't solve this?** (churn risk, lost deals, support cost, competitive gap)

Write a problem statement. Use whichever fits:

**When there's end-user impact:**
> "[Segment] developers building [type of app] can't [do what] because [gap], which means their end-users [experience what pain]."

**When it's developer/admin-only:**
> "[Segment] developers/admins can't [do what] because [gap], which costs them [time/money/risk]."

### 4. Assign Tracks
Determine which product surfaces this feature touches. **Backend is always a consideration** — every feature has a backend component, and sometimes it's the only track needed.

Customize these tracks to match your product surfaces (see `context/product.md`):

**Backend** — Server-side APIs, services, infrastructure?
- [ ] New API endpoints
- [ ] New service/capability
- [ ] Changes to existing backend logic
- [ ] Infrastructure/scaling considerations
- [ ] This is backend-only (no client-side changes needed)

**SDK/API** — New client-side API methods, events, or configuration?
- [ ] New methods/properties
- [ ] New events/callbacks
- [ ] Configuration changes
- [ ] Backward compatibility concern

**UI Components** — New or modified user-facing components?
- [ ] New component
- [ ] Modification to existing component
- [ ] Styling/theming changes

**Admin/Dashboard** — Settings, toggles, or new screens in the admin panel?
- [ ] Feature toggle (enable/disable)
- [ ] Configuration screen
- [ ] Analytics/reporting
- [ ] New section or page

**Track assignment:**
- Backend only
- Backend + Admin/Dashboard (no client-side changes)
- Backend + SDK/API
- Backend + SDK/API + UI Components
- Backend + SDK/API + UI Components + Admin/Dashboard (full combo)
- Other combo: [list which tracks]

### 5. Initiative Check
Quick check against `context/initiatives.md`:
- Does this align with an active initiative? Which one?
- Alignment: Direct / Supporting / None

*If this came from /prioritize, this is already scored. Just carry it forward.*

### 6. Size Signal
Not an estimate — a gut-level scope assessment so /spec and leadership know what they're getting into.

**Categories:**

- **Small — Tweak or extension**
  - Extends existing capability
  - Touches 1 surface
  - Single platform or trivial cross-platform
  - Example: "Add a new parameter to an existing method"

- **Medium — Notable feature**
  - New behavior but within existing patterns
  - Touches 1-2 surfaces
  - Multi-platform but straightforward
  - Example: "Add read receipts to group chat"

- **Large — New capability**
  - Net-new capability that doesn't exist today
  - Touches 3+ surfaces
  - All platforms, may need new backend service
  - Example: "Message translation across languages"

- **Extra Large — Platform shift**
  - Changes how the product fundamentally works
  - Touches all surfaces + significant backend
  - May require migration for existing customers
  - Example: "End-to-end encryption"

Factors to consider:
- How many surfaces? (more surfaces = bigger)
- New capability or extending existing? (new = bigger)
- Backend/infra changes needed? (yes = bigger)
- Backward compatibility risk? (yes = bigger)

## Output
Use `templates/problem-brief.md` format. The problem brief should contain:

```
## Problem Brief: [Feature/Problem Name]

**Product:** [Product name]
**Source:** [/prioritize output | exec decision | client: name]
**Initiative:** [Which initiative, if any] ([Direct/Supporting/None])
**Size:** [Small/Medium/Large/Extra Large] — [one-line reason]

---

### Raw Request
[Exact words of the original request]

### Problem Statement
[The reframed problem — 1-2 sentences]

### Who's Affected
- **Developers:** [What they can't do]
- **End-users:** [What experience gap exists] (or "N/A — admin/developer-only feature")
- **Workaround today:** [What they do instead]

### Pattern
- Similar requests: [count]
- Clients asking: [names/segments]
- First requested: [when]
- Competitive: [do competitors have this?]

### Tracks
- [ ] Backend: [brief scope if applicable]
- [ ] SDK/API: [brief scope if applicable]
- [ ] UI Components: [brief scope if applicable]
- [ ] Admin/Dashboard: [brief scope if applicable]

### Initiative Alignment
[Which initiative and how it connects — 1-2 sentences]

### Size Signal
[Size category + reasoning: what makes this small/medium/large/XL]

### Stakes
[What happens if we don't build this — 1-2 sentences]
```

This problem brief is the input for /spec.

## State of the Art Assessment
After completing the problem brief, add an assessment:

```
### State of the Art

**Assessment:** [Table stakes / Catching up / State of the art / Ahead of market]

**Reasoning:** [Why this assessment — based on competitor analysis
from the pattern search]

**What would make this "ahead of market"?** [If we're catching up
or at parity, what twist or approach would put us ahead? This seeds
thinking for /spec.]
```

**Categories:**
- **Table stakes** — Every competitor has this. Not having it is a disqualifier.
- **Catching up** — Competitors have this, we don't. We're closing a gap.
- **State of the art** — Matches the best in market.
- **Ahead of market** — No one does this, or we're doing it significantly better.

This assessment carries forward into /spec, where the competitor analysis goes deeper and the "ahead of market" opportunity gets explored.

## What This Skill Does NOT Do
- Does not propose solutions — that's /spec
- Does not create UI designs — that's /design
- Does not estimate effort — that's engineering's concern
- Does not decide whether to build — that decision was already made (by /prioritize or by exec)
