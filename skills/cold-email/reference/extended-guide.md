# cold-email — Extended Reference

## Reading Results

- **Work out expected positives first.** At 0.4 positives per 100 contacted, an 80-lead campaign expects 0.3. One campaign can't compare variants; it can only screen a source.
- **Don't read before step 2 has sent**, and report counts next to every rate.
- **Default rules:** keep a source at 2+ positives or 1 call per ~80 leads, extend at 1, kill at 0 after step 2; promote a slot at 3+ positives and 2 more than every other slot, pooled.
- **Write "inconclusive"** and move on rather than change copy on fewer than about 3 positives.
- **Check placement and cost, not just winners.** Total reply rate including out-of-office under 0.5% warns of spam placement; about 2% or more suggests the primary inbox. Track prospects contacted per positive reply (PCPL) and aim for under 500 on cold segments. Google Workspace recipients replied about 4 times as often as Microsoft 365 ones in Sales.co's 2026 data, so split lists by provider where you can. Positives and booked calls still decide winners. See [benchmarks.md](reference/benchmarks.md#diagnostics-placement-cost-and-provider).

Sample-size math, the decision table with its caveats, readout cadence, and a weekly readout template are in [readout-and-sample-size.md](reference/readout-and-sample-size.md).

---

## Quality Check

Before presenting, gut-check:

- Does it sound like a human wrote it? (Read it aloud, and check for the AI tells below)
- Would YOU reply to this if you received it?
- Does every sentence serve the reader, not the sender?
- Is the personalization connected to the problem?
- Is there one clear, low-friction ask?
- Is Email 1 35 to 50 words (never over 75), and do the subject plus first 20 words read like a note from a colleague?
- Does Line 1 quote at least 3 words verbatim from a real signal, with the source URL kept? If there's no signal, does it open with a problem-first question instead of a compliment?
- Does it pass the spam-word lint, with numbers written casually?
- Is spintax on every step, and did a test send confirm every bracket closes and every variable renders or falls back?
- Is the sequence 2 to 3 steps, and is the subject variant (name vs topic) logged as a test?
- Is the campaign's Source x ICP x Angle x Offer x CTA combination logged in the ledger?

---

## What to Avoid

- Opening with "I hope this email finds you well" or "My name is X and I work at Y"
- Jargon: "synergy," "leverage," "circle back," "best-in-class," "leading provider"
- Feature dumps. One proof point beats ten features
- AI tells, which prospects spot in the first line and delete:
  - Contrast reveals ("It's not about X, it's about Y") and "no X, no Y, no Z" lists
  - A claim followed by a comma and more restating clauses
  - Self-answered questions ("The result? 40% more meetings.") and colon reveals. A real question you want them to answer is fine
  - Stock phrases: "Here's the thing," "I'll be honest," "Quick question" as an opener, "Say goodbye to," "Unlock," "Take it to the next level"
  - Em dashes
  - For the full blacklist, use the **copywriting** skill's AI-tells reference
- HTML, images, or multiple links
- Fake "Re:" or "Fwd:" subject lines
- Invented compliments when you have no real signal ("love what you're building")
- Identical templates with only {{FirstName}} swapped
- Asking for a 30-minute call in the first touch. A short call ask with two proposed times and a real proof point is a variant to test, not something to avoid
- "Just checking in" follow-ups

---

## Data & Benchmarks

The references contain performance data if you need to make informed choices:

- [benchmarks.md](reference/benchmarks.md) - Reply rates, placement and cost diagnostics (total reply rate, PCPL, Google vs Microsoft), conversion funnels, expert methods, common mistakes
- [deliverability.md](reference/deliverability.md) - Sending domains, mailboxes, mailbox-provider rules, warmup, spam-word lint, spintax hygiene, monitoring, stop-loss rules
- [sending-ops.md](reference/sending-ops.md) - Inbox admission, daily caps, capacity math, stuck leads, refills, brand separation, daily plumbing check
- [experiment-design.md](reference/experiment-design.md) - One campaign per source, standard variant slots, permutations, naming, ledger, metric definitions, new-project checklist
- [readout-and-sample-size.md](reference/readout-and-sample-size.md) - Expected positives, detectable lift, keep/extend/kill rules, readout cadence, weekly readout
- [linkedin-outreach.md](reference/linkedin-outreach.md) - LinkedIn profile, limits, sequence, copy, automation risk
- [multichannel-cadence.md](reference/multichannel-cadence.md) - Cadences by tier, cross-channel rules, calls, video, direct mail, ads
- [outbound-plays.md](reference/outbound-plays.md) - Value-first teardown, product-led, problem-led, and founder-led plays
- [reply-handling.md](reference/reply-handling.md) - Reply types, positive-reply definition, speed, booking, early objections, agent permissions
- [personalization.md](reference/personalization.md) - 4-level personalization system, three-word verbatim rule, research signals
- [subject-lines.md](reference/subject-lines.md) - Subject line data, name vs topic A/B test, hard bans
- [follow-up-sequences.md](reference/follow-up-sequences.md) - 2 to 3 step cadence, angles, breakup emails
- [frameworks.md](reference/frameworks.md) - All copywriting frameworks with examples

Use this data to inform your writing - not as a checklist to satisfy.

---

