# reverse-engineer-marketing — Extended Reference

## Stage 7: Find What Moved the Curve

```bash
```

- Moves within six weeks of each other form one **cluster**. Credit the cluster, never a single move inside it.
- **Lift** = average month-over-month growth in the three months from the cluster's start, minus the three months before, in percentage points. It's computed for visits and, if present, brand searches.
- **Leading channel**: rank correlation between a channel's monthly move count and growth zero, one, and two months later. The script declines to call it under 18 months of data or 6 moves on the channel.

How to read the output, including the confounders to name, is in [reference/timeline-analysis.md](reference/timeline-analysis.md).

## Stage 8: Your Gap

Compare the target with the user's own company, stage by stage, so the plays address what the user is actually missing.

- **Compare like with like.** Put the target's third-party estimate next to the **same vendor's** estimate of the user's domain. Never compare a vendor estimate with the user's GA4 numbers.
- **Then use the user's real data for depth.** Search Console: which of the target's winning page families the user has, and their impressions. Analytics: the user's channel mix and signup conversion. Ad accounts: which networks the user runs.
- **Fill a gap table:**

| Funnel stage | Target (evidence) | User | Gap |
|---|---|---|---|
| Acquisition: search | 480 `/templates/*` pages, ~41% of non-brand traffic (Observed) | 12 template pages, 900 impressions/mo (GSC) | Page family missing |
| Referral | "Made with" badge on free outputs since 2024-12 (Observed) | No badge | Loop missing |

If the user has no data connected, run the same third-party checks on their domain and mark the comparison as estimate vs estimate. `teardown.mjs compare target.com --you yours.com` plus one more competitor gives a quick signal-by-signal list of what the target has that the user doesn't.

### Where They're Weak

Then turn it around: where is the target losing? Mine 1-2 star reviews (`reviews`), "switched from" and alternative posts, price rises, search families they dropped, markets they left, and slow support from stage 3. Group the complaints into themes with counts and dates, and check which line up with a dated move. Each theme the user can solve becomes a play: an alternative page, a switching offer, a positioning angle, a battle card. Method, sources, and the rules for comparative claims are in [reference/weak-spots.md](reference/weak-spots.md).

## Stage 9: Plays

Turn the gaps into plays. Rank them by strength of evidence, whether the move started before the inflection, its lift, the size of the user's gap, and fit with the user's stage, budget, and channels.

Each play includes:
- What it is, with the evidence (Observed or Inferred, linked)
- **The skill that runs it** and, for repeat work, **the loop that keeps it going** (see [reference/play-routing.md](reference/play-routing.md))
- Effort (a day, a week, a quarter), time to first result, the metric to watch, and cost to try
- **A paste-ready prompt** that invokes that skill with the specifics filled in: the pages to build, the posts to write using the formula from stage 6, the events to track

Before the plays, list **what won't transfer**: advantages that aren't a play you can run, such as brand searches, years of accumulated links, or an audience and funding the user doesn't have. If most of the target's search traffic is its brand name, say so here, and don't treat total traffic as the model.

Also list **plays to skip**: ones that look good but the evidence doesn't support, or that worked because of something the user doesn't have (a big round, an existing audience, a famous founder). End with **the one play to start this week**. The output template is in [reference/playbook-template.md](reference/playbook-template.md).

---

## Watch Mode

Once a teardown exists, rerun it monthly and report only what's new.

1. Re-run `stack`, `history`, `hero`, `site`, `dns`, `subdomains`, `jobs`, and `reviews`, plus the industry pack's commands (`shopify`, `cfpb`, `fdic`, `filings`, `adoption`), check the ad libraries and paid promotion, and pull the last month's posts and new interviews. Append new dated moves to a fresh `moves.csv`.
2. Diff the new log against the old one:
   ```bash
   ```
3. Report only meaningful new moves: a new ad network, a new page family, a new loop, a pricing change, a new content format, a burst of hiring in one channel, a new complaint theme.

   **Launch radar:** when two or more of these land within a few weeks (a new subdomain, a trademark filing, new job titles in one area, a sitemap jump, a new domain verification), flag a likely launch and say what it points to. Write "no new moves" when there are none, which is the usual result.
4. For each new move, say whether it changes a play and which skill to hand it to.

To schedule it, run it as the growth-move watch loop in **marketing-loops**, keeping the dated move logs as its state.

## Output Format

In `teardowns/<target>/`:

1. **`playbook.md`** (`content.md` in Content mode, `watch-<month>.md` in Watch mode, `teardowns/landscape/landscape.md` in Landscape mode): summary, scorecard, curve and inflection, timeline, funnel findings, inside-the-product storyboard, team claims, hidden signals, content patterns, gap table, where they're weak, plays with prompts, plays to skip, method notes
2. **Data**: `traffic.csv`, `moves.csv`, `moves-vs-growth.csv`, `urls.csv`, `voices.csv`, `jobs.csv`, `reviews.csv`, `inside/emails.csv`, posts per channel
3. **Screenshots**: `inside/screens/`, numbered in flow order
4. **Contact sheets**: top vs bottom thumbnails per channel
5. Optionally a one-file HTML page with the curve, every move pinned to it, and a copy button per prompt

**Method notes** always list: sources and pull dates, blocked pages, images not read, total data cost, every Inferred claim, the accounts created and demos booked (with dates), and that there's no affiliation with the target.

## Common Mistakes

| Mistake | Fix |
|---|---|
| Crediting the move right before the jump | Credit the cluster; name funding, press, and category trends that overlap |
| Stitching two vendors into one curve | One source per curve; note it in the method notes |
| Comparing GA4 with a vendor estimate | Estimate vs estimate from the same vendor, then GA4 and GSC for depth |
| Ranking posts across channels | Rank within each channel only |
| Describing images from captions | Open the file or mark it "not read" |
| A pixel = the company runs ads there | A pixel is Inferred; check the ad library for Observed ads |
| Signing up under a made-up identity | Real name, real company, the user's domain, and approval first |
| Skipping the industry pack | Run `detect`, confirm the industry, and load its pack before stage 2 |
| Copying staged urgency | Check timers and stock counts in two sessions before treating them as a lever |
| Taking a founder's story as the timeline | Label it "reported" and check it against the dated data |
| Generic plays ("post more on LinkedIn") | Name the skill, the formula, the assets, and the metric |
| Calling one angry thread a weakness | A theme needs five or more low reviews across more than one month |
| Treating a gap nobody fills as an opportunity | Check search demand and Wayback first; it may have been tried and dropped |

## Task-Specific Questions

1. Which company, and over what window?
2. Teardown, content only, quick, funnel hack, landscape, or watch?
3. What's your company, stage, and which channels can you actually run?
4. Is Search Console, analytics, a prompt tracker, or an ad account connected?
5. Can the agent sign up, book a demo, or buy under your name, which inbox should it use, and what's the purchase budget?
6. Which data tools do you have, and what's the budget cap?

