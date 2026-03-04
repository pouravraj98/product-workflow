# /prioritize — Rank Feature Requests Per Product

## When to Use
- During planning cycles to decide what to build next
- When a product's backlog needs ordering
- When leadership asks "what should we focus on for [product]?"
- **NOT used when:** an executive or key client has already decided (those skip to /decode)

## Context
Read before starting:
- `context/initiatives.md` — Company initiatives (primary lens) and product list

## How It Works
Your company may have multiple products, each with its own feature request backlog. Prioritization runs **per product** and picks the **top N features** to implement (N varies by product — some products may have 3 priorities, others 7).

Products are listed in `context/initiatives.md`. Each product has its own backlog in your project management tool.

## Where Feature Requests Live
All feature requests should be in a dedicated project or board in your project management tool (e.g., Linear, Jira, GitHub Issues). Each request should be labeled by product.

## Questions to Ask Before Starting
Before pulling the backlog, ask these to get the right context:

1. **Which product are we prioritizing?** (pick one, or run for all)
2. **How many features can this product realistically take on this cycle?** (helps set the top N)
3. **Are there any features already committed or promised to clients?** (these are pre-locked, not up for ranking)
4. **Has anything changed with initiatives since last prioritization?** (new initiative, shifted goals, dropped initiative)
5. **Any recent competitive moves we should factor in?** (competitor launched something, new player in market)
6. **Any deals in pipeline where a specific feature is the deciding factor?**

*Not all questions need lengthy answers — some may be "no" or "same as before." The point is to surface context before scoring.*

## Steps

### 1. Load Initiatives
Pull current company initiatives from `context/initiatives.md`.
These are the scorecard.

### 2. Pick the Product
Either:
- Run for a specific product: `/prioritize [product-name]`
- Run for all products in one pass

### 3. Pull That Product's Backlog
- Fetch open feature requests from your project management tool, filtered by the product label
- Include: title, description, requesting clients, creation date

### 4. Cluster by Problem
Don't rank individual requests. Group them by underlying problem.

Many requests are the same problem in different words:
- "Add message translation" + "Multi-language support" + "Localization" = same problem
- "Better error handling" + "Error codes" = related but different

For each cluster:
- **Problem statement**: One sentence — the real problem, not the feature ask
- **Request count**: How many individual requests map to this
- **Clients**: Who's asking

### 5. Score Each Cluster

#### Primary: Initiative Alignment
For each cluster, ask:

- **Does this serve an active initiative?** Which one?
- **How strongly?**
  - **Direct:** Moves an initiative metric (e.g., "role-based permissions" directly serves an Enterprise Readiness initiative)
  - **Supporting:** Enables initiative progress (e.g., "better error messages" supports an Improve Onboarding initiative)
  - **None:** No connection to current initiatives

Features with direct initiative alignment get prioritized first.

#### Secondary: Demand + Competitive
- How many clients are asking?
- Are we losing deals or at churn risk because of this gap?
- Do competitors have this already?

### 6. Pick Top N
From the scored clusters, select the top priorities for this product:

- The number varies per product — pick as many as the product can realistically take on this cycle
- Initiative-aligned features fill the top slots
- Remaining slots go to highest demand + competitive urgency
- If few clusters have strong cases, pick fewer — don't pad the list

### 7. Present

```
## [Product Name] — Top Priorities

### Company Initiatives
1. [Initiative 1]
2. [Initiative 2]

---

### Top N

1. [Problem cluster name]
   - Initiative: [Initiative name] (Direct)
   - Demand: [X] clients, $[Y] ARR
   - Why: [One line on why this is #1]

2. [Problem cluster name]
   - Initiative: [Initiative name] (Direct)
   - Demand: [X] clients + high support ticket volume
   - Why: [One line]

3. [Problem cluster name]
   - Initiative: [Initiative name] (Supporting)
   - Demand: [X] clients
   - Why: [One line]

4. [Problem cluster name]
   - Initiative: None
   - Demand: [X] clients, highest request count
   - Why: [One line — high demand despite no initiative fit]

5. [Problem cluster name]
   - Initiative: None
   - Demand: [Competitor] shipped this last quarter
   - Why: [One line — competitive catch-up]

### Not Now (Notable Parked Items)
- [Cluster]: [Brief reason it's not top N]
- [Cluster]: [Brief reason]
```

## Output
- Ranked list per product with reasoning
- For each picked item, pre-fill a problem brief (using `templates/problem-brief.md`) ready for /decode
- Create or update a document with the ranking in your project management tool

## Running for All Products
When running for all products at once, output a summary view:

```
## Priority Overview

| Product         | Priorities                                              |
|-----------------|---------------------------------------------------------|
| [Product 1]     | [Problem 1], [Problem 2], [Problem 3], ...              |
| [Product 2]     | [Problem 1], [Problem 2], ...                           |
| [Product 3]     | [Problem 1], [Problem 2], [Problem 3], [Problem 4], ... |
```

## State of the Art Assessment
After presenting the ranked list, include an assessment for each top priority:

```
### State of the Art Check

| Priority | Assessment | Reasoning |
|----------|-----------|-----------|
| [Feature 1] | Catching up | Competitors already have this. We're closing a gap. |
| [Feature 2] | State of the art | No competitor does this. First-mover advantage. |
| [Feature 3] | Table stakes | Every product in this space has this. Must-have. |
| [Feature 4] | Ahead of market | Goes beyond what competitors offer. Differentiator. |
```

**Categories:**
- **Table stakes** — Every competitor has this. Not having it is a disqualifier.
- **Catching up** — Competitors have this, we don't. We're closing a gap, not leading.
- **State of the art** — Matches the best in market. Competitive parity with the leaders.
- **Ahead of market** — No one does this, or we're doing it significantly better. True differentiator.

This helps leadership see: are we spending the cycle catching up, or are we building something that sets us apart?

## What This Skill Does NOT Do
- Does not make the final decision — leadership picks from the ranked options
- Does not write PRDs — that's /spec
- Does not estimate effort — that's engineering's job
- Does not handle exec/client-driven requests — those bypass this entirely
- Does not set or change initiatives — those come from leadership
