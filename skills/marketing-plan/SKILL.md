---
name: marketing-plan
description: "When the user wants a full marketing or go-to-market plan for a client, an advised company, or their own product, or asks how to sequence or prioritize several initiatives with a fixed team and budget: channels, budget, team, goals across AARRR, market sizing. For positioning first, see product-marketing. For ideas only, see marketing-ideas."
---

# Marketing Plan

Build fractional-CMO-grade quarterly and annual marketing plans anchored to Synter's live channel economics, attribution, CRM pipeline, SEO/AI visibility, and forecasts.

## Synter MCP Tools Used

### Read & Audit Tools

- `get_brand_guidelines`
- `list_connected_accounts`
- `get_account_spend_summary`
- `get_paid_media_report`
- `get_attribution`
- `get_crm_deals`
- `google_search_console_get_performance`
- `get_llm_visibility_overview`
- `forecast_campaign`
- `get_campaign_plan`

### Execution & Staging Tools (Full Synter MCP)

- `create_campaign_plan`
- `publish_plan_document`
- `upsert_plan_entity`
- `document_authoring_apply`

> Note: Execute read and audit tools freely ($0 read cost). Staging or write calls require explicit approval on full Synter MCP (`https://mcp.synterai.com`) and are omitted from read-only directory listings.

## Synter MCP Execution Workflow

1. Audit live channel footprint, spend efficiency, and attribution reality with `list_connected_accounts`, `get_account_spend_summary`, `get_paid_media_report`, `get_attribution`, and `get_crm_deals`.
2. Fold organic demand and AI search positioning into the mix via `google_search_console_get_performance`, `get_llm_visibility_overview`, and `get_brand_guidelines`.
3. Model phased budget allocations and KPI targets with `forecast_campaign` and reconcile against `get_campaign_plan`.

### Staged Execution Steps (Full Synter MCP)

- When moving from audit to execution, stage mutations using the full-MCP tools listed above, verify brand context with `get_brand_guidelines`, and run `run_launch_preflight` before activating any live spend or outbound change.
- Keep all customer-facing outputs grounded in live workspace tool outputs rather than assumed metrics.

## When to use

Invoke this skill when:

- A user is starting a new client engagement as a fractional CMO or marketing consultant
- A founder needs a 12-month marketing roadmap they can share with their team or investors
- A team wants to consolidate scattered marketing work (SEO research, brand voice docs, audit findings, onboarding analyses) into a single coherent plan
- The user explicitly asks for a "marketing plan," "growth plan," "GTM plan," "fCMO plan," "AARRR plan," or "90-day + 12-month marketing roadmap"
- An existing scored audit (from any prior current-state assessment) needs to be sequenced into an action plan

**Do not use** when the user wants a tactical execution document for a single channel (use the channel-specific skill instead - `emails`, `ads`, `seo-audit`, `onboarding`, etc.), or when the user just wants marketing ideas without commitment to a plan (use `marketing-ideas`).

## How this skill is invoked

```
/marketing-plan {client-name-or-domain}
```

Examples:
- `/marketing-plan quietude.app`
- `/marketing-plan acme-saas`
- `/marketing-plan` (will prompt for client name)

On invocation, the skill reads `~/marketing-plans/{client-slug}/progress.md` and resumes based on the state machine documented in `reference/methodology.md` Step 1.1.2 (fresh → INIT → REVIEW → FINALIZE → finalized). Finalized plans are never silently overwritten - the user is asked whether to revise as v{N+1}, start fresh, or re-open a section.

**Path safety.** Build `{client-slug}` only by slugifying the client name to lowercase `[a-z0-9-]` (strip everything else); reject `..`, `/`, and absolute paths, and never read or write outside `~/marketing-plans/`. On a shared machine this keeps one client's plan - and their data - from leaking into another client's context.

## The three phases

The full workflow lives in `reference/methodology.md`. Quick summary:

### Phase 1 - INIT (research + intake)

Read all available materials about the client. Pull SEO, analytics, and billing data through whatever tools are connected, such as an Ahrefs, GA4, or Stripe MCP server, or an export the client provides. Check which are available; don't assume any is connected. Conduct structured intake covering: client overview, ICP, current funnel state, funding state, team composition, marketing budget, channels currently active, what's already been done, what's in-flight, what's stuck, tooling stack. Save to `research.md`.

Use the embedded 17-section current-state rubric (`reference/current-state-rubric.md`) as your scoring lens for Section 3 - score each section 0-5 against available materials.

### Phase 2 - REVIEW (walk through each of 13 sections interactively)

Present each section's draft in chat. For each section you can:
- Approve as-is ("good," "next")
- Adjust ("change X to Y")
- Add observations ("also mention Z")
- Expand ("go deeper on this")

Save each confirmed section to the progress file as you go. The skill is resumable - if interrupted, run `/marketing-plan client-name` again to pick up at the next unfinished section.

### Phase 3 - FINALIZE (compile + verify + publish)

Compile all 13 sections into `final_plan.md`. Run a verification pass: confirm cross-references (marketing-ideas idea numbers, related skills, MCP integrations) are accurate; check for machine-specific paths that shouldn't ship; ensure the brand voice matches what was captured in the strategic frame.

Optionally offer to publish to a **private GitHub repo** (e.g., `{client-org}/{client-context}/marketing/plan.md`), only with explicit client authorization to share this plan with that repo's members. Plans contain confidential budgets, metrics, and funding details. Before cloning, copying, committing, or pushing, verify private visibility and confirm client authorization; if either is missing or cannot be verified, keep the plan local and explain the blocker.

## The 13-section plan structure

Full template lives in `reference/plan-template.md`. The structure:

1. **Executive summary** - 3 big bets, 90-day priorities, 12-month outcome. Written so it can be lifted into an investor or board update.
2. **Strategic frame** - Category claim, ICP distilled, business-model logic, brand voice non-negotiables.
3. **Current state** - Team, budget, what's done, what's in-flight, what's stuck. Scored against the embedded 17-section current-state rubric (`reference/current-state-rubric.md`).
4. **Acquisition** - How strangers become aware. Channels current + planned + skipped, 90-day and 12-month moves, skills + tools.
5. **Activation** - How a new user has an experience that converts. Onboarding, first session, App Store / signup, paywall, lifecycle setup.
6. **Retention** - How a converted user stays and deepens. Lifecycle flows, churn prevention, win-back, support-as-marketing.
7. **Referral** - How retained users bring more users. Ambassador / affiliate / Guides / WOM mechanics.
8. **Revenue** - Pricing, packaging, upsells, bundles, hardware-to-software, B2B ACV.
9. **90-day roadmap** - Weeks 1-2 (Unblock), 3-4 (Foundation), 5-8 (Velocity), 9-12 (Compound). AARRR-tagged, owner-assigned.
10. **12-month outlook** - Quarterly milestones tied to funding-stage capability unlocks.
11. **Marketing operations stack** - Marketing skills + MCP/API integrations mapped to each AARRR stage. Capability unlocks by funding stage.
12. **Tactical idea bank** - All 139 ideas from `marketing-ideas` cross-referenced to AARRR + client-specific status (Now / Q2 / Q3+ / Q4+ / Skip).
13. **Measurement, RACI, open decisions, appendix** - North-star metric, leading indicators by stage, RACI table, blocking decisions, links to deeper docs.

## The AARRR framing

AARRR replaces the older "channels and tactics" approach because it forces every recommendation to be funnel-stage-tagged, which makes the plan executable in priority order.

Full primer in `reference/aarrr-framework.md`. Quick rule:

- **Acquisition** = strangers → aware (top of funnel)
- **Activation** = aware → first valued experience (signup, onboarding, first session)
- **Retention** = repeat users (lifecycle, churn prevention, deepening engagement)
- **Referral** = retained users → bring more users (programs, viral mechanics)
- **Revenue** = monetization (pricing, upsells, bundles, ACV expansion)

Brand and content are **cross-cutting**, not their own AARRR stage - they serve every stage.

When the plan defines stage metrics, every rate divides matching closed
windows: an activation rate counts only cohorts whose observation window has
ended (a trial still inside its window is pending, not failed - keep it out of
the denominator and label it pending).

When the request fixes the shape of an allocation (exactly three channels, a
stated total), the allocation is exactly those lines summing to exactly that
total. Carve the experimental layer inside a channel's line and name it in
the rationale ("$800 of the $5,000 paid-social line is held for creative
tests"). A separate reserve row makes the channels sum to less than the total.
This takes precedence over adding an experimental budget "on top" (below),
which applies when the total is yours to set.

When the request supplies a positioning line, quote it once in full and reuse
its own words in each channel's message. A paraphrase that drops its terms
reads as a different positioning; an angle that departs from it on purpose is
labeled as the challenger. Every roadmap phase, the last included, names what
ships and what it depends on.

## Marketing as investing - the north-star framing

AARRR gives the plan its *structure*. This gives it its *spine*. Every plan should read as if written by someone who believes the following - and the exec summary and strategic frame should reflect it.

- **Marketing is like investing.** Treat the plan as a **compounding portfolio**, not a campaign calendar. Buy-and-hold assets (SEO content, a newsletter, a community, a referral loop) over one-off spikes. Diversify - no single channel carries the plan. Time in market beats timing the market.
- **No silver bullets, a hundred golden pellets.** There is no one move that fixes growth. The plan wins by stacking many small compounding assets. Be suspicious of any recommendation that promises to be *the* thing.
- **One asset, many returns.** A single well-made asset should pay off across the portfolio: a cornerstone piece ranks in search, earns backlinks, feeds the newsletter, seeds social, and becomes a conference talk. When sequencing moves (Sections 4-9), prefer assets with the most downstream reuse.
- **Audition, not an auction.** You earn attention by being worth paying attention to - you don't buy your way to a captive audience. Marketing is **non-deterministic**: the same input doesn't guarantee the same output, so the plan runs a portfolio of bets and doubles down on what works.
- **Hope is not a strategy.** Every move in the plan names its mechanism and its leading indicator. "Post more and hope it works" is not a line item. If a move can't be tied to a measurable, name it as an experiment with a kill criterion.

### The market-quality gate - problem size × frequency

Before planning *how* to market, sanity-check *what* is being marketed. Score the core problem the product solves on two axes:

- **Size** - how painful/valuable is the problem when it occurs? (small → large)
- **Frequency** - how often does the customer feel it? (rare → constant)

|  | **Low frequency** | **High frequency** |
|---|---|---|
| **Large problem** | Winnable but expensive to keep top-of-mind (long sales cycles, retargeting-heavy) | **Best quadrant - build here.** Big + frequent = marketing compounds |
| **Small problem** | Weakest - hard to justify attention or spend | Habit-forming but easy to churn on price; needs strong retention |

Use it as a **strategic gate in Section 2 (Strategic frame)**: name which quadrant the product sits in. Big-and-frequent problems reward the compounding-portfolio approach most. If the product sits in a weaker quadrant, say so plainly - it constrains realistic CAC, channel mix, and the budget math downstream, and it belongs in Section 13's open decisions rather than being papered over.

When the gate raises "is this market big enough?", size it with `reference/market-sizing.md`: TAM/SAM/SOM, four triangulated methods (bottom-up, search-led, competitor-led, channel-led), a 10-factor attractiveness scorecard, and confidence-labeled ranges in place of single precise numbers.

## The current-state rubric

The plan's "Current State" section scores the client against the embedded 17-section rubric. Full rubric in `reference/current-state-rubric.md` - it's the source of truth, not a derivative of any external skill.

If the user already has a separately scored audit, ingest those scores directly into Section 3. Otherwise, score from available materials using the rubric as your lens - mark "scored from materials" in the section header so the team can push back where they have better data.

## Cross-references - skills this plan integrates with

1. **`marketing-ideas`** - 139 proven marketing tactics. Section 12 of the plan cross-references every one to AARRR + client status. Detail in `reference/idea-cross-reference.md`.
2. **`product-marketing`** - Sets up the foundational `brand context (`get_brand_guidelines` / `brand-voice` skill)` context file (positioning, ICP, voice). Read this first; Section 2 (Strategic frame) builds on it.
3. **AARRR-stage-specific skills** - `onboarding`, `signup`, `emails`, `referrals`, `pricing`, etc. The "Marketing operations stack" (Section 11) maps these to AARRR stages.

The plan is **opinionated about which skills serve which stages.** Full mapping in `reference/ops-stack-mapping.md`.

## The marketing operations stack

This is the differentiator of an fCMO-style plan vs. a generic marketing plan. The plan doesn't just say *what* to do - it says *what skills and tooling execute it.*

A small team + an fCMO + the marketing-skills library + MCP integrations can output the work of a 15-20-person traditional marketing org. The plan must show this stack explicitly, AARRR-stage by AARRR-stage.

Full mapping in `reference/ops-stack-mapping.md`.

## Funding-stage capability unlocks

Every plan must include explicit "what changes when funding closes / when budget unlocks" reasoning. This makes the plan investor-friendly (founders mid-raise see what they're buying) and operationally honest (we're not pretending the team can spend $50K/mo on paid before the round closes).

Standard tiers in `reference/funding-stage-unlocks.md`:
- **Pre-seed / bootstrapped** - $0-$2K/mo total marketing spend; organic only
- **Seed close** - $5-$15K/mo paid test budget; first marketing hire
- **Seed deployment** - $20-$50K/mo paid; second marketing hire
- **Series A** - $50-$150K/mo paid; performance + content + designer; international consideration
- **Series B+** - $150K+/mo paid; brand campaigns; PR firm; full-stack marketing org

Use these as anchors. Adjust for category (consumer apps and ecommerce can spend more; deep-tech B2B may spend less).

## Setting the budget scientifically

The funding-stage anchors above tell you *what's in the ballpark*. To set the actual number defensibly, use one of two methods (full detail in `reference/budget-planning.md`):

1. **Revenue-Based (5-40% of ARR)** - start from comfortable spend, forecast resulting revenue. Best when historical CAC data exists.
2. **Goal-Based** - reverse-engineer the budget from the revenue target. Formula: `[(New ARR / (ARPC × 12)) × CAC] / annual retention rate`. Best for fundraising or when the goal is fixed.

Always add **10-20% experimental budget** on top - CAC is the main dependency, and the experimental layer is what funds the next-channel investment before the current one plateaus.

For VC-backed Series A+ clients, anchor the 12-month outlook against the **3-3-2-2-2 rule** (3× in years 1-2, 2× in years 3-7 from $1M ARR).

## Growth patterns - the real shape of SaaS growth

Pitch decks show hockey sticks. Real growth is a series of S-curves with plateaus between them. Full framework in `reference/growth-patterns.md`. Key implications for the plan:

- **Phase identification** - $0-10K ARR (grueling), $10K-100K (treacherous middle), $100K-1M (acceleration). Section 3 names the current phase; Section 10 sequences the next.
- **Linear vs step-function** - most healthy SaaS growth is linear (predictable additions per month) punctuated by step-functions (enterprise tier launch, new segment, channel breakthrough). The plan should describe both honestly - not promise exponential.
- **S-curve layering** - Channel × Product × Market. Start the next S-curve while the current one is still growing. Riding any single S-curve to its ceiling before investing in the next produces multi-month plateaus.
- **70/20/10 resource allocation** - split the plan's effort/budget across current (70%), next (20%), and experimental (10%) initiatives so the next S-curve is always funded before the current one plateaus.
- **Weekly tracking cadence** - review leading indicators weekly and watch for S-curve plateau signals; a flattening curve is the trigger to shift weight toward the next one, not a reason to push harder on the current.

## Team and agency model

Strategy lives in-house. Execution can - and often should - be outsourced. Full framework in `reference/team-and-agency-model.md`. Three implications for every plan:

1. **First hire is a strategist, not a tactician.** Look for a **π-shaped marketer** (two deep skill sets) - common high-leverage combos: Product Marketing + Growth Marketing, Product Marketing + Content Marketing, Growth Marketing + Content Marketing.
2. **Title conservatively.** First marketing hire is almost always Manager or Lead, not VP or CMO. Inflated titles paint the org into a corner when you scale.
3. **Use contractors and small niche agencies for execution.** Most pre-Series-A companies should rely on individual contractors for nearly all outsourced work; deepen agency relationships as the company moves into Growth Stage and Scale Stage.

## Extended Reference

Detailed frameworks, templates, and extended examples for this skill are stored in [reference/extended-guide.md](reference/extended-guide.md). Read it when you need the full deep-dive playbooks or output templates.

## Related skills

- **`product-marketing`** - Run first. Captures positioning, ICP, voice in `brand context (`get_brand_guidelines` / `brand-voice` skill)` so every section of the plan references the same foundation.
- **`marketing-ideas`** - Source of the 139 tactics in Section 12.
- **`customer-research`** - Deepens the ICP and voice-of-customer inputs that feed Section 2 (Strategic frame).
- **`onboarding`** - Deep work on Section 5 (Activation).
- **`emails`** - Deep work on Section 6 (Retention) + onboarding emails in Section 5.
- **`referrals`** - Deep work on Section 7 (Referral).
- **`pricing`** - Deep work on Section 8 (Revenue).
- **`seo-audit`** / **`ai-seo`** / **`programmatic-seo`** - Deep work on the SEO portion of Section 4 (Acquisition).
- **`ads`** / **`ad-creative`** - Deep work on the paid portion of Section 4 once budget unlocks.
- **`launch`** - Deep work on launch moments inside Section 4 / Section 9.

## Safety & Approval Gates

- **Read-first verification:** Run read and audit tools before proposing edits or executing campaigns.
- **Approval-gated writes:** Require explicit operator approval before launching spend, modifying budgets, publishing live pages, sending outbound emails, or changing tracking containers.
- **Evidence over assumptions:** Never fabricate metrics, conversion counts, or zero values when a connected data source is missing or unavailable.
