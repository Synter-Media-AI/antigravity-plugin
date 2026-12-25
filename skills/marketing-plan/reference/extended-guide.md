# marketing-plan — Extended Reference

## What every plan must customize

A generic plan is a failed plan. Every plan must explicitly customize for:

1. **Current marketing budget** - exact $/mo, broken down by line (paid, tools, headcount, retainers). Plus blended CAC (must include salaries, content costs, tools, retainers - not just paid ad spend) and current %-of-ARR allocation.
2. **Unit economics** - ARPC, annual retention rate, LTV. These feed the budget math in Section 8 and Section 10.
3. **Team composition and surface area** - every person who touches marketing, with what they own. Identify whether the strategic owner (if there is one) is π-shaped, T-shaped, or tactical-only.
4. **What the client is currently doing** - by channel, with status (working / not / TBD).
5. **What they've already done that should be acknowledged** - past launches, PR moments, content, partnerships. Don't write a plan that ignores work they're proud of.
6. **Phase of SaaS growth** - $0-10K ARR / $10K-100K / $100K-1M / $1M+. Each phase has its own binding constraint.
7. **Future funding milestones** - when the next round closes, what budget tier that unlocks, and which capability comes online (first hire, paid channels, agency relationship).
8. **The marketing skills mapped to specific moves** - every move in the AARRR sections names the skill that executes it.
9. **The API/MCP/tool connections that enable execution** - every move names the tooling that makes it doable without hiring.

If you can't confirm any of these in INIT, list them in Section 13's "Open decisions" - never gloss over them. **CAC unknown is the highest-impact open decision** - every revenue projection depends on it.

## Common client-type variations

Plan structure stays consistent. What changes:
- **B2B SaaS** - Acquisition leans on SEO + content + outbound + LinkedIn. Activation = signup + product trial. Retention = product engagement + CSM motion. Referral = customer advocacy. Revenue = expansion / NRR.
- **D2C consumer app** - Acquisition leans on App Store + paid social + influencer + PR. Activation = onboarding + first session + paywall. Retention = lifecycle email + push. Referral = sharing mechanics. Revenue = subscription + upsell.
- **Hardware-led** - Acquisition leans on PR + retail + Amazon + Shopify SEO. Activation = unboxing + setup + first use. Retention = software companion + community. Referral = gifting + reviews. Revenue = blended LTV hardware + accessories + subscription.
- **Marketplace** - Activation has two sides (supply + demand). Retention is repeat transaction frequency. Revenue is take-rate × GMV.
- **Developer tool** - Acquisition leans on technical content + DevRel + documentation SEO. Activation = first build / first integration. Retention = depth of integration. Referral = team adoption.

Detail in `reference/client-types.md`.

## Quality bar

What separates a good plan from a generic one:

**Good plan signals:**
- Every move names the AARRR stage it serves
- Every recommendation is anchored in real client data (their actual budget, their actual team, their actual current channels)
- The 90-day roadmap has owners, not just actions
- The funding-stage section explains what changes when the next round closes
- The ops stack section names specific skills + MCPs per move
- The idea bank shows what we're *not* doing and why (skipped ideas with rationale)
- The exec summary can stand alone - could be lifted into an investor update
- Open decisions are explicit, not glossed over

**Failure modes to avoid:**
- Listing tactics without sequencing
- Recommending things the team can't execute at current size
- Pretending paid budget exists before the round closes
- Glossing over uncomfortable metrics (e.g., churn) instead of naming them as open decisions
- Generic language ("build a community," "improve SEO") without specific moves
- Ignoring brand voice - every plan section must respect the client's voice rules
- Padding the plan with skills/ideas the client doesn't actually need
- Not acknowledging work the team has already done

**Check and fix before delivering.** After the Phase 3 verification pass, check the compiled draft against every signal and failure mode above, one by one. Copy this into your reply and mark each line:

```
Quality bar
- [ ] Every move names its AARRR stage (fix in §4-8)
- [ ] Recommendations use the client's real budget, team, and channels (fix in §3 and the section that drifted)
- [ ] 90-day roadmap has an owner on every action (fix in §9)
- [ ] Funding-stage changes are explained (fix in §10-11)
- [ ] Ops stack names skills and tools per move (fix in §11)
- [ ] Idea bank includes skipped ideas with rationale (fix in §12)
- [ ] Exec summary stands alone (fix in §1)
- [ ] Open decisions are explicit, including CAC and churn if unknown (fix in §13)
- [ ] Moves are sequenced, sized to the current team, and specific (fix in §4-9)
- [ ] No paid budget before the round closes (fix in §8-10)
- [ ] Brand voice holds in every section (fix against §2)
- [ ] No padding: every skill and idea serves this client (fix in §11-12)
- [ ] Past work is acknowledged (fix in §3)
```

When an item fails, go back to the section named in parentheses, revise it, update `final_plan.md`, and check that item again, plus any section that cites the one you changed. Deliver only when every item passes, or list the ones that can't pass yet (missing client data, for example) as open decisions in §13.

## Output format

The final deliverable is a single markdown file: `~/marketing-plans/{client-slug}/final_plan.md`.

Headers (`## 1. Executive summary`, etc.) are H2 for clean Notion paste. Tables for any structured comparison (RACI, idea bank, ops stack). Status legend for the idea bank. Internal references to other sections use `§N` (e.g., "see §5 for Activation detail").

Length expectation: ~8,000-12,000 words for a comprehensive plan. Shorter is fine if the client is early-stage with limited surface area; longer is fine if the client has years of history to acknowledge.

## File layout per plan

```
~/marketing-plans/
└── {client-slug}/
    ├── materials/         # Client-provided files (decks, audit output, brand-voice doc, etc.)
    ├── research.md        # Research record written during INIT
    ├── progress.md        # State machine - phase, current_section, approved artifacts, plan_version
    ├── sections/
    │   ├── 01.md          # Each approved section saved as a canonical artifact
    │   └── ...            # Zero-padded so they sort in order
    └── final_plan.md      # Compiled deliverable (FINALIZE output)
```

The full schema for `progress.md` and the resumption decision tree live in `reference/methodology.md` Steps 1.1.1 and 1.1.2.

## Task-specific questions (used during INIT)

The full intake questionnaire lives in `reference/methodology.md`. The most important questions:

1. **Funding state** - What round are you in? How much raised so far? Burn? Runway? Upcoming rounds and timing?
2. **Team** - Who are all the people who touch marketing? What does each own? Where are the gaps?
3. **Budget** - What's the current monthly marketing spend, broken down by paid acquisition, tools, retainers, headcount? What budget unlocks when the next round closes?
4. **Current channels** - What's working today? What's not? What have you not tried yet?
5. **Already done** - What past campaigns / launches / content / PR moments should this plan acknowledge?
6. **In-flight** - What's drafted but not shipped? What's blocking each item?
7. **Tooling stack** - What's wired? Customer.io / Mailchimp / Resend? Shopify / Stripe / App Store Connect? GA4 / Mixpanel / Amplitude? GitHub / Notion / Figma?
8. **Beta or GA?** - If product is in beta, what's the GA timeline? Throttling? What gates exist?
9. **The most important thing to fix this quarter** - founder's read.
10. **The most important thing to ignore this quarter** - what looks important but isn't.

## How exhaustive should the plan be?

Default to comprehensive. Founders share a plan with their team and investors; brevity here is false economy. A 10,000-word plan with the right structure is more useful than a 3,000-word plan that misses the ops stack or the idea bank.

That said: don't pad. Every section should be **dense, not bloated**. If a section has nothing to say, write that explicitly - "Q4+ - long-game / not in scope for this 12-month plan" is honest and useful.

## A note on tone

This plan is written for founders who are sharp, busy, and skeptical of marketing-speak. Write like a thoughtful colleague, not a deck-slide-writer. No jargon for jargon's sake. Direct claims, named tradeoffs, explicit assumptions. When unsure, name the open question rather than guessing.

The exec summary should be short enough to read in 60 seconds. The rest should reward deep reading.

