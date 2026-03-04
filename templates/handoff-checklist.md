# Handoff Checklist Template
Use this to verify `/handoff` completeness before handing to engineering.

---

## Handoff: [Feature Name]

**Product:** [Chat / Calling / AI Agents / Notifications / Moderation]
**Tracks:** [Backend / SDK / UI Kit / Builder / Dashboard]
**State of the Art:** [Table stakes / Catching up / State of the art / Ahead of market]
**PRD:** [Link to Linear document]
**Design:** [Link to design files]
**Prototype:** [Link to working prototype]

---

### Context for Engineering
**Problem:** [One-line from /decode]
**Who:** [Segment and client info]
**Why:** [2-3 sentences on why we're building this]

**Quality Bar:**
[From State of the Art — is this "ship it cleanly" or "make it exceptional"? What should eng pay extra attention to?]

### Issues Created

**Backend Track:**
- [ ] [Issue ID] — [title]
- [ ] [Issue ID] — [title]

**SDK Track:**
- [ ] [Issue ID] — [title] (per platform if needed)

**UI Kit Track:**
- [ ] [Issue ID] — [title]
- [ ] [Issue ID] — Builder: [title]

**Dashboard Track:**
- [ ] [Issue ID] — [title]

### Pre-Handoff Checklist

**Issues:**
- [ ] All tracks have parent + sub-issues created
- [ ] Backend issues created
- [ ] Cross-track dependencies linked and blocking relationships set
- [ ] Each issue has problem context (WHY)
- [ ] Acceptance criteria are experience-based
- [ ] Platform scope is clear

**Artifacts:**
- [ ] PRD linked as Linear document
- [ ] Design files linked (if UI Kit or Dashboard)
- [ ] Working prototype linked (if relevant)

**Docs:**
- [ ] Docs checklist attached to every issue
- [ ] Each doc item specifies what to cover (not just "docs needed")

**Risk:**
- [ ] Breaking changes flagged (if any)
- [ ] Migration scope documented (if breaking)
- [ ] Phased release plan documented (if multi-phase)

### Implementation Order
```
Phase 1: [which tracks]
Phase 2: [which tracks]
```

### Breaking Changes
- [ ] No breaking changes
- [ ] Breaking changes documented: [details]
