---
name: quickstart
description: Sign in to Synter through browser OAuth, confirm the workspace and connected ad accounts, and run a first report or campaign plan. Use when the user is new to Synter or asks how to get started.
---

# Get started with Synter

1. Call `get_connection_status`. If Antigravity shows an Authenticate prompt for the Synter MCP server, complete the browser sign-in, then retry. If sign-in fails, open Customizations > Installed > MCP Servers and click Authenticate next to Synter. Never ask for credentials in chat.
2. Call `list_connected_accounts` and show the workspace, platform, account name, and account ID. If an account is missing, use the **connect** skill.
3. For connected GA4 accounts, use `ga4_get_properties`, then `ga4_get_report` with the selected property and requested period. Use the tool's returned schema for parameters.
4. Offer a first task: a **report**, a **conversion-tracking** audit, a **media-plan**, or a **launch** plan. Do not claim access to accounts or data that the tools did not return.

The plugin connects to the hosted Synter MCP server at https://mcp.synterai.com over OAuth. A Synter account is required; new users can sign up at https://synterai.com.

Reads do not require approval. Show the exact scope and get explicit approval before account changes or spend changes. More help: **help** or https://synterai.com/contact.
