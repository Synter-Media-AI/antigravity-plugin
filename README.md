# Synter for Antigravity

Synter is a hosted MCP server for paid advertising. This plugin connects Antigravity to your Synter workspace so the agent can review performance, audit conversion tracking, and plan campaigns across the ad accounts you have connected, such as Google Ads, Meta, LinkedIn, Microsoft Ads, and Reddit, plus GA4.

Anything that changes an account or spends money waits for your explicit approval. Antigravity also asks before each MCP tool call unless you allow it in your permission policy.

## Requirements

- A Synter account ([sign up](https://synterai.com)). Plans and billing: https://synterai.com/pricing.
- At least one ad account or GA4 property connected in Synter at https://synterai.com/settings/credentials.

## Install and sign in

Install directly from the public GitHub repository:

```bash
agy plugin install https://github.com/Synter-Media-AI/antigravity-plugin
```

Once the Antigravity Marketplace listing is approved, you will also be able to install it with `agy plugin install synter@antigravity-plugins-partners` or from **Customizations > Marketplace** in the Antigravity App.

The plugin adds one remote MCP server, `synter`, at `https://mcp.synterai.com` (Streamable HTTP). It uses OAuth 2.1 with PKCE and dynamic client registration, so there is no API key to paste. On first use, sign in through your browser: in the Antigravity App, click **Authenticate** next to the Synter server under **Customizations > Installed > MCP Servers**; in the CLI, open `/plugin`, expand **synter** under Installed, and choose **Sign in**. Then run `/quickstart`.

## What's included

- **MCP server:** `synter` (remote, OAuth). Tools cover connection status, connected accounts, performance pulls per platform, GA4 reports, attribution, spend reconciliation, pixel health, account audits, forecasts, budget proposals, ad copy, audiences, creative assets, and campaign plans with preflight, approval, and execution.
- **Rules:** `rules/AGENTS.md` (always on: approval before spend, account confirmation, no invented IDs or numbers) and `rules/brand-and-safety.md` (applied when writing copy or changing campaigns).
- **Skills** (`skills/`, 170 verified Synter skills, run as `/<name>` — core entry points below):
  - Get started: `quickstart`, `connect`, `help`, `learn`
  - Reporting and measurement: `report`, `executive-reporting`, `attribution`, `roas-calculator`, `platform-benchmarks`, `anomaly-detector`
  - Audits: `conversion-tracking`, `pixel-capi-auditor`, `campaign-structure-auditor`, `geo-integrity-audit`, `ad-policy-compliance`, `creative-fatigue-detector`, `negative-keywords`, `llm-visibility-audit`
  - Planning and launch: `media-plan`, `launch`, `replicate`, `optimize`, `dayparting`, `audience`, `audience-expansion-strategy`, `linkedin-ads-targeting`, `first-party-data-strategy`, `competitor-analysis`, `utm-builder`
  - Creative: `ad-copy-generation`, `landing-page-creation`, `ugc-creative-brief`, `video-ad-scriptwriter`

## Example prompts

- List my connected ad accounts and show the last 7 days of spend by platform.
- Which campaigns are pacing over budget this week?
- Audit conversion tracking on my Google Ads account and list what's broken.
- Draft a paused LinkedIn campaign plan for this landing page and show it to me before anything goes live.

## Data and safety

The plugin contains no credentials, hooks, or local executables. All tool calls go to Synter's hosted server over HTTPS and act only on accounts you connected and authorized. Writes require your approval; new campaigns are drafted as plans and reviewed with a preflight before execution.

[Source](https://github.com/Synter-Media-AI/antigravity-plugin) · [Privacy](https://synterai.com/privacy) · [Terms](https://synterai.com/terms) · [Docs](https://synterai.com/docs/mcp) · [Support](https://synterai.com/contact) · [Security](SECURITY.md)
