---
name: ai-seo
description: "When the user wants to get cited and recommended in AI answers (ChatGPT, Perplexity, AI Overviews), or asks why AI cites a competitor, which content gets cited, or whether llms.txt or a page format is worth it: AEO, GEO, AI visibility, agent-readable sites. For technical and on-page SEO, see seo-audit. For structured data, see schema."
---

# AI SEO

Audit and improve brand visibility, citations, and extractability inside ChatGPT, Perplexity, Gemini, Claude, and coding agents using Synter's LLM Visibility and crawler readiness tools.

## Synter MCP Tools Used

### Read & Audit Tools

- `get_llm_visibility_overview`
- `discover_llm_visibility_prompts`
- `list_llm_visibility_opportunities`
- `list_llm_visibility_sightings`
- `audit_llm_crawler_readiness`
- `audit_coding_agent_readiness`
- `get_coding_agent_visibility`
- `measure_coding_agent_discovery`

### Execution & Staging Tools (Full Synter MCP)

- `run_llm_visibility_scan`
- `recommend_llm_visibility_strategy`
- `update_llm_visibility_project`
- `find_llm_citation_listicles`
- `audit_review_site_profiles`
- `generate_jsonld_schema_markup`
- `draft_wikipedia_article`
- `sync_wikidata_entity`

> Note: Execute read and audit tools freely ($0 read cost). Staging or write calls require explicit approval on full Synter MCP (`https://mcp.synterai.com`) and are omitted from read-only directory listings.

## Synter MCP Execution Workflow

1. Baseline brand citation share and missing prompts using `get_llm_visibility_overview`, `discover_llm_visibility_prompts`, and `list_llm_visibility_sightings`.
2. Identify high-value citation gaps with `list_llm_visibility_opportunities` and check AI bot access via `audit_llm_crawler_readiness`.
3. Assess developer and agentic discovery surfaces with `audit_coding_agent_readiness`, `get_coding_agent_visibility`, and `measure_coding_agent_discovery`.

### Staged Execution Steps (Full Synter MCP)

- When moving from audit to execution, stage mutations using the full-MCP tools listed above, verify brand context with `get_brand_guidelines`, and run `run_launch_preflight` before activating any live spend or outbound change.
- Keep all customer-facing outputs grounded in live workspace tool outputs rather than assumed metrics.

## Reference Routing

Start with this skill's core workflow. Open a reference when the user's question needs that detail; read additional references only when their topics are relevant.

| User questions | Local reference |
|---|---|
| Which index does each AI engine cite from? How is AI search different from SEO, what does Google officially say, and what is query fan-out? | [How AI search works](reference/how-ai-search-works.md) |
| Why can an agent not read our site? Are bot access, discovery files, or HTML blocking it? Can an agent sign up or check out for the user, through WebMCP or a skill file for our product? | [Agent readiness](reference/agent-readiness.md) |
| AI barely shows up in referrals. How do we measure delayed visits, branded search, and pipeline from AI answers? | [AI attribution](reference/ai-attribution.md) |
| Is AI saying something wrong about our price, features, or limits? How do we find and fix the source? Do our pages, docs, and site chat state the same facts? | [Answer accuracy](reference/answer-accuracy.md), [Fact consistency](reference/fact-consistency.md) |
| Which vendor does Claude Code or Cursor pick when a user says "deploy this"? How do we become the tool an agent installs mid-task? | [Agent defaults](reference/agent-defaults.md) |
| Why are we cited but absent from the shortlist? Can our own buyer's guide help competitors? How should we measure recommendations? | [Citations vs. recommendations](reference/citations-vs-recommendations.md) |
| How should we structure a definition, comparison, or FAQ? What makes an answer block useful on its own? | [Content patterns](reference/content-patterns.md) |
| How does the approach differ for product pages, docs, local businesses, or ecommerce? Which content type should we improve? | [Content types](reference/content-types.md) |
| Did an engine change which page formats it cites? Should we still invest in listicles or comparison pages? How do we separate a shift from noisy measurements? | [Format volatility](reference/format-volatility.md) |
| Should we publish LinkedIn posts, articles, or company-page content? What makes that content discoverable and citable? | [LinkedIn citations](reference/linkedin-ai-citations.md) |
| How do we run AEO in other languages and countries? Is ChatGPT Shopping worth it for our product? | [Multilingual and commerce](reference/multilingual-and-commerce.md) |
| What belongs in an OKF bundle? Is it an established AI-search requirement or an emerging experiment? | [Open Knowledge Format](reference/okf.md) |
| Which prompts should we track, how often, which topics are we losing, and how do we test multi-turn buying conversations? | [Prompt portfolio](reference/prompt-portfolio.md) |
| Where should we start for a particular AI engine? Which search and training crawlers should we distinguish? | [Platform ranking factors](reference/platform-ranking-factors.md) |
| Why does AI describe our positioning incorrectly? How can third-party consensus reinforce a specific use case? | [Positioning and consensus](reference/positioning-and-consensus.md) |
| How should a video's title, captions, chapters, or description support citations? What should we check before publishing? | [YouTube citations](reference/youtube-ai-citations.md) |

Read these bundled files from the installed skill directory; do not substitute a remote repository URL for a local reference. If a file is missing, say which reference is unavailable and use the core workflow without claiming to have read it. For time-sensitive statistics, platform behavior, or tool claims in any reference, check the source date and weigh evidence in this order: official platform documentation, then controlled experiments, then large observational datasets (often vendor research), then practitioner case studies. When documentation and observational data conflict, follow the documentation for eligibility and crawler controls and treat the data as a hypothesis to test. Never turn a study's percentage into a client forecast without matching engine, industry, language, market, and date.

## Before Starting

**Check for product marketing context first:**
Check workspace brand context first via `get_brand_guidelines` and workspace brand skills (`brand-voice`, `positioning-angles`, `audience-icp`) before asking questions. Use that context and only ask for information not already covered or specific to this task.

Gather this context (ask if not provided):

### 1. Current AI Visibility
- Do you know if your brand appears in AI-generated answers today?
- Have you checked ChatGPT, Perplexity, or Google AI Overviews for your key queries?
- What queries matter most to your business?

### 2. Content & Domain
- What type of content do you produce? (Blog, docs, comparisons, product pages)
- What's your domain authority / traditional SEO strength?
- Do you have existing structured data (schema markup)?

### 3. Goals
- Get cited as a source in AI answers?
- Appear in Google AI Overviews for specific queries?
- Compete with specific brands already getting cited?
- Optimize existing content or create new AI-optimized content?

### 4. Competitive Landscape
- Who are your top competitors in AI search results?
- Are they being cited where you're not?
- Do you have Wikipedia coverage or a presence on review sites?

---

## How AI Search Works

Each engine cites from a search index (Google's for AI Overviews and Gemini, Bing-based for ChatGPT and Copilot, Brave's for Claude), so confirm priority pages are in the index behind each engine the user cares about before any content work. Traditional SEO gets you ranked; AI SEO gets you **cited**, and strong rankings still predict AI visibility, so treat structure as a layer on top of SEO. Google says AI Overviews and AI Mode need no special markup or separate AI content, while ChatGPT, Claude, Perplexity, and Copilot reward extractable structure; AI search also fans each query out into related queries, so cover the full topical cluster.

Read [how-ai-search-works.md](reference/how-ai-search-works.md) once before doing anything else: the platform landscape table, the critical stats, Google's official stance against the multi-platform reality, and query fan-out for Google and ChatGPT.

---

## AI Visibility Audit

Before optimizing, assess your current AI search presence.

### Step 1: Check AI Answers for Your Key Queries

Test 10-20 of your most important queries across platforms:

| Query | Google AI Overview | ChatGPT | Perplexity | You Cited? | Competitors Cited? |
|-------|:-----------------:|:-------:|:----------:|:----------:|:-----------------:|
| [query 1] | Yes/No | Yes/No | Yes/No | Yes/No | [who] |
| [query 2] | Yes/No | Yes/No | Yes/No | Yes/No | [who] |

**Query types to test**, spread across buyer awareness stages and written the way people actually type into a chat box:
- Problem-aware: "How do I [problem your product solves]?"
- Solution-aware: "What is [your product category]?" / "Best [category] for [use case]"
- Product-aware: "[Your brand] vs [competitor]" / "Is [your brand] good for [use case]?"
- Most aware: "[Your brand] pricing" / "Does [your brand] integrate with [tool]?"

Keep the list to prompts that would change revenue. A citation for a glossary question ("what is gross profit?") rarely sells anything. Track prompts like keywords: collapse wording variants of the same intent into one core prompt, then run each several times.

### Step 2: Analyze Citation Patterns

When your competitors get cited and you don't, examine:
- **Content structure** - Is their content more extractable?
- **Authority signals** - Do they have more citations, stats, expert quotes?
- **Freshness** - Is their content more recently updated?
- **Schema markup** - Do they have structured data you're missing?
- **Third-party presence** - Are they cited via Wikipedia, Reddit, review sites?

**Turn findings into work.** If an assistant states something wrong or vague about you, the page that should state that fact isn't saying it plainly; fix that page first. If you're absent, the sources it cites for the prompt are your target list for PR, review sites, and directories.

### Step 3: Content Extractability Check

For each priority page, verify:

| Check | Pass/Fail |
|-------|-----------|
| Clear definition in first paragraph? | |
| Self-contained answer blocks (work without surrounding context)? | |
| Statistics with sources cited? | |
| Comparison tables for "[X] vs [Y]" queries? | |
| FAQ section with natural-language questions? | |
| Supported structured data matching visible content (e.g., Article, Product, Organization)? | |
| Expert attribution (author name, credentials)? | |
| Recently updated (within 6 months)? | |
| Heading structure matches query patterns? | |
| AI crawler policy matches discovery and training goals? | |

Google states that ["Structured data isn't required for generative AI search"](https://developers.google.com/search/docs/appearance/ai-features), stopped showing FAQ rich results on May 7, 2026, and retired HowTo rich results in September 2023. Check the **schema** skill's Google feature-support guidance before implementing schema types.

### Step 4: AI Bot Access Check

Audit AI user agents by purpose. Search-discovery, user-triggered retrieval, model-training, and product-control tokens are not interchangeable:

- **Search discovery:** `OAI-SearchBot` (ChatGPT), `PerplexityBot`, `Claude-SearchBot`, `meta-webindexer` (Meta AI), and the conventional search crawlers (`Googlebot`, `Bingbot`) that feed an answer product
- **User-triggered retrieval:** `ChatGPT-User`, `Claude-User`, `Perplexity-User`, and `meta-externalfetcher`; vendor handling can differ from automatic crawlers, so verify the current documentation
- **Potential model training:** `GPTBot`, `ClaudeBot`, and `meta-externalagent`
- **Google product controls:** `Google-Extended` covers certain training and grounding uses; Search Console separately controls Search generative AI inclusion. Check the [EEA aggregator/supplier eligibility and control scope](reference/platform-ranking-factors.md#eea-aggregator-and-supplier-features) before recommending an opt-out.

Default to one wildcard (`User-agent: *`) rule that allows agents, and add named groups only for deliberate exceptions such as a training opt-out; an allowlist of named crawlers silently excludes agent search APIs that run their own crawlers, and a named group replaces the `*` rules for that bot. Check each relevant user-agent group and any WAF or CDN rules separately. A publisher can allow search discovery while disallowing model-development crawlers; do not infer that blocking a training crawler necessarily blocks citations. See [reference/platform-ranking-factors.md](reference/platform-ranking-factors.md) for the full robots.txt configuration.

---

## Extended Reference

Detailed frameworks, templates, and extended examples for this skill are stored in [reference/extended-guide.md](reference/extended-guide.md). Read it when you need the full deep-dive playbooks or output templates.

## Related Skills

- **seo-audit**: For traditional technical and on-page SEO audits; **link-building** for earning links and mentions on the third-party pages AI engines cite
- **schema**: For implementing structured data that helps AI understand your content
- **content-strategy**: For planning what content to create
- **competitors**: For building comparison pages that get cited
- **programmatic-seo**: For building SEO pages at scale
- **copywriting**: For writing content that's both human-readable and AI-extractable
- **lead-magnets**: For packaging an owned course or content library as an installable agent skill (different from public-site AI visibility)

## Safety & Approval Gates

- **Read-first verification:** Run read and audit tools before proposing edits or executing campaigns.
- **Approval-gated writes:** Require explicit operator approval before launching spend, modifying budgets, publishing live pages, sending outbound emails, or changing tracking containers.
- **Evidence over assumptions:** Never fabricate metrics, conversion counts, or zero values when a connected data source is missing or unavailable.
