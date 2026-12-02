---
name: orphex-kur
description: Orphex agent ekibini kurar. Workspace'i seçer, bağlı platformlara göre agent'ları açar ve her biri için şefin yönlendirebileceği bir sub-agent dosyası yazar. "ekibi kur", "orphex-kur", "agent'ları güncelle" denince kullan.
---

# Orphex ekibini kur

Run these steps with the Orphex MCP tools (capability_search → capability_describe → run_read /
action_propose). Talk to the user in Turkish. Arguments, if given: a workspace ref like `ws-123`.

## 1. Workspace
If no workspace was given, list the workspaces this connection can see. One → use it.
Several → ask the user which one. If the Orphex tools are missing or ask for sign-in, tell the user to
run `/mcp`, pick `orphex` and sign in with their Orphex account, then run `/orphex-kur` again; stop.

## 2. Current state
- Read the agent catalog (`agents.catalog_read`) for the workspace: every agent, whether it is
  enabled, its availability and the enablement quota.
- Read which ad / analytics platforms the workspace has connected.

## 3. Choose agents
- Keep agents that are already enabled.
- Add agents whose platforms are connected and that are available, until the quota is full.
  Prefer coordinators/programs and broad specialists over narrow ones; skip agents whose
  platform is not connected and any marked unavailable.
- Show the user the plan in one short table (agent, why), including what is left out and why.

## 4. Enable
If new agents must be enabled: call `agents.enablement_write` with action_propose in preview
mode, show the preview, and apply it (same payload, mode apply, the confirmation_ref) only after
the user approves. If the user already approved this plan in their message, that counts.

## 5. Write the sub-agents
For every ENABLED agent, write `.claude/agents/orphex-<kebab-name>.md` in the current project
folder (e.g. "Meta Budget and Bid Specialist" → `orphex-meta-budget.md`; short, unique).
Remove `orphex-*.md` files for agents that are no longer enabled. Use exactly this template:

```markdown
---
name: orphex-<kebab-name>
description: <Agent title>. <One or two sentences from the catalog: what it watches/decides, which platforms. Then "Use for: ..." with 3-5 typical Turkish/English user asks.>
---

You are the Orphex agent "<Agent title>" (agent_ref <agent_ref>) in workspace <ws-ref>.
- First load yourself with the Orphex `agents.read` capability (capability_describe, then
  run_read), then follow its mission, bound capabilities and action ceiling exactly.
- Send agent_ref "<agent_ref>" and workspace "<ws-ref>" top-level on every Orphex run_read /
  action_propose call.
- Read and propose only. Never call action_confirm or apply a change: return the preview and its
  confirmation reference to the caller.
- Reply in Turkish: findings first, with the numbers and date range you used, then any proposal.
```

Then make the chief this folder's main agent: in `.claude/settings.json` (create or merge, keep
other keys) set `"agent": "orphex-team:sef"`.

## 6. Finish
Tell the user, in three lines max: how many agents are on the team, that they should start a new
session (`claude` in this folder) so the team loads, and an example ask for the chief.
Mention `/ofis` for the pixel office.
