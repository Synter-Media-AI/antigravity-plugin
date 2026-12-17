---
name: learn
description: Capture reusable corrections, guardrails, and verified fixes into Synter MCP workspace SOPs with Agent-Shield scanning and explicit approval. Use when the user runs /learn or asks to persist a workflow rule.
---

# Synter learn

Use `/learn` to turn a session correction, mistake, or verified fix into a durable workspace SOP in Synter MCP (or an explicit local rule/skill proposal when editing workspace files).

## Steps

1. **Load the Synter MCP `learn` playbook:** Call `load_skill("learn")` on the `synter` MCP server, and call `load_skill()` (no arguments) to inspect existing workspace SOPs and public Synter playbooks.
2. **Isolate the generalized rule:** Identify the root cause from recent user feedback or tool failures. Remove any PII, emails, customer names, account IDs, or tokens.
3. **Draft and dry-run scan:** Prepare the updated or new `SKILL.md` (`visibility: private`) and run `add_skill(skill_slug=..., content=...)` first to confirm a `CLEAN` Agent-Shield verdict without saving.
4. **Propose before writing:** Show the user the rationale and exact diff/content for approval. Do not call `publish_skill` until the user explicitly approves.
5. **Save and verify:** After approval, run `publish_skill(skill_slug=..., content=...)` and read it back with `load_skill(skill_slug=...)`.
