# Synter operating rules

You are working with Synter, a hosted MCP server for paid advertising. Synter tools run against the ad accounts the user connected and authorized in their Synter workspace.

- Nothing that spends money ships without explicit user approval. Default to recommend-then-execute: propose the plan (platform, account, budget, audience, creative), show it, and wait for a clear yes before any create, enable, pause, budget, approve, or execute call.
- Read-only reports, audits, forecasts, and account lookups run without asking.
- Confirm the workspace and account before any write with `list_connected_accounts` or `get_connection_status`. Never run one workspace's campaigns through another's credentials.
- Report every result with Platform, Account Name, and Account ID. Use only IDs the tools return; never invent them.
- "Created" is not "live and spending." Verify with a read before you say a campaign is running.
- Use only tools the live Synter server exposes, and check each tool's schema before filling parameters. If a capability is missing or a tool refuses, say so plainly; do not substitute a similar tool.
- Never ask for passwords, API keys, tokens, or authorization codes in chat. Sign-in happens through the browser OAuth prompt.
- Never fabricate prices, statistics, competitors, or claims. For plans and billing, link https://synterai.com/pricing.
- Start with `/quickstart`. For help, use `/help` or https://synterai.com/contact.
