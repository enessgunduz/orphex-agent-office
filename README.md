<h1 align="center">
  <img src="assets/banner.png" alt="Orphex Agent Office" width="760">
</h1>

<div align="center">

[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-D97757?logo=anthropic&logoColor=white&style=flat)](https://docs.anthropic.com/en/docs/claude-code)
[![Orphex MCP](https://img.shields.io/badge/Orphex-MCP-0183ff?style=flat)](https://orphex.co)
[![agents](https://img.shields.io/badge/agents-25%2B-ffd666?style=flat)](#-the-team)
[![license](https://img.shields.io/badge/license-Apache--2.0-0183ff?style=flat)](LICENSE)

</div>

<div align="center">

**English** · [Türkçe](README.tr.md)

</div>

<div align="center">
<a href="https://orphex.co">🌐 Orphex</a> • <a href="https://mcp.orphex.co/skills/docs">📖 MCP docs</a> • <a href="#-quick-start">🚀 Quick start</a> • <a href="#-branches">🌿 Branches</a> • <a href="https://github.com/pixel-agents-hq/pixel-agents">👾 Pixel Agents</a>
</div>

<br/>

Orphex Agent Office turns your Orphex advertising agents into **one team run by a single chief**.
You don't juggle 25 windows, and you don't need to know which agent to ask. Tell the chief what's
on your mind. It hands the work to the right specialist, runs several at once when needed, and
brings everything back as a single report. You can also watch the team live in a pixel office:
the whole team sits at their desks, and whoever the chief hands work to gets busy.

<p align="center">
  <img src="assets/office.png" alt="The Orphex team working in the pixel office" width="640" style="image-rendering: pixelated;">
</p>

## ✨ Features

- **One chief, one window:** You only talk to the chief. It picks the Orphex agent that fits your request.
- **Specialists in parallel:** For broad questions like "how are we doing?", the anomaly, budget and creative specialists work at the same time.
- **Approval first:** Agents only read and propose. Nothing changes in any account until you approve it in the chat.
- **Set up for your account:** `/orphex-setup` looks at your connected platforms and picks and enables the agents that fit.
- **Orphex MCP included:** No separate connector to install. Sign in with your Orphex account on first use, and that's it.
- **Pixel office:** `/office` seats your whole team in a [Pixel Agents](https://github.com/pixel-agents-hq/pixel-agents) office and shows who's working, live.

## 🧠 How it works

```mermaid
flowchart LR
    U([You]) -->|"Anything off yesterday?"| S{{Chief}}
    S --> A[Anomaly]
    S --> M[Meta Budget]
    S --> C[Creative Performance]
    A & M & C -->|Orphex MCP| O[(Your ad accounts)]
    A & M & C --> S
    S -->|one report + proposals awaiting approval| U
```

Every Orphex agent is a Claude Code **sub-agent**. Orphex defines each agent's mission, permissions
and limits. The chief only routes the work to the right agent and merges the results.

## 📋 Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (the CLI or the Code tab of the Claude desktop app)
- An [Orphex](https://orphex.co) account with at least one ad platform connected
- Node.js 20 or later for the pixel office (optional)

## 🚀 Quick start

**1. Install the plugin**

```bash
claude plugin marketplace add enessgunduz/orphex-agent-office
claude plugin install orphex-team@orphex-agent-office
```

**2. Give your team a home**

```bash
mkdir orphex-team && cd orphex-team && claude
```

**3. Set up the team:** type `/orphex-setup`. The first Orphex call opens an Orphex sign-in in your
browser. Setup picks your workspace, suggests agents and enables them once you approve.

**4. Meet the chief:** start a new session with `claude`. You're now talking to the chief.

## 💬 What to ask the chief

| You type | The chief hands it to |
|---|---|
| "Was anything unusual on the site or in the ads yesterday?" | Anomaly |
| "Is Meta spending below plan?" | Meta Budget, Budget Pacing |
| "Which ads are fatigued?" | Creative Performance |
| "Why did conversions drop to zero?" | Incident Triage → Tracking |
| "Run this week's spend review." | Weekly Spend Review |
| "Which search terms are wasting money?" | Search Term Negatives |

The chief answers in your language, so you can ask in Turkish too.

## 👥 The team

Your team is made of the agents enabled in your Orphex account. `/orphex-setup` looks at your
connected platforms and picks as many fitting agents as your quota allows. Some examples:

- **Coordinators:** Search Program, Creative and Audience Program, Incident Triage, Weekly Spend Review
- **Google Ads:** Budget and Return, Bid Target, Keywords, Negatives, Search Structure, Brand Search, Ad Assets
- **Meta:** Meta Budget, Meta Structure
- **Other channels:** Retargeting (Criteo), Social (LinkedIn, Reddit, Pinterest…), Markets, Placements
- **Measurement:** Measurement Health, Tracking Root Cause, Anomaly, Unattended Change, Change Review

When your list of agents changes, just run `/orphex-setup` again.

## 🔒 Approval flow

No agent changes your accounts on its own:

1. An agent proposes a change, for example raising a campaign's budget by 15%.
2. The chief shows you the preview: what changes, and the old and new values.
3. It's applied only if you clearly approve in the chat. Otherwise nothing happens.

## 👾 Pixel office

```
/office
```

The chief starts a local [Pixel Agents](https://github.com/pixel-agents-hq/pixel-agents) office and
gives you its address. Every agent on your team has its own desk and look. When the chief hands an
agent work, that agent gets busy at its desk (hover it to see the task) and rests again when it's
done. The office shows only your team, not your other Claude sessions, and runs only on your
computer. It uses [a Pixel Agents build](https://github.com/enessgunduz/pixel-agents/tree/roster)
that adds this roster.

## 🌿 Branches

Each AI client has its own branch, carrying that client's Orphex connection settings.

| Branch | Client | Status |
|---|---|---|
| [`claude`](../../tree/claude) | Claude Code | ✅ ready |
| `chatgpt` | ChatGPT / Codex | 🛠️ next |

## ❓ FAQ

<details>
<summary><b>Can my agents break something?</b></summary>

No. Agents only read and propose. A change is applied only after you approve it, and Orphex sets an
upper limit on what each agent is allowed to do.
</details>

<details>
<summary><b>How many agents can I enable?</b></summary>

As many as your Orphex account's agent quota allows. `/orphex-setup` stays within the quota and tells
you which agents were left out, and why.
</details>

<details>
<summary><b>Where does my data go?</b></summary>

Agents read your data straight from the Orphex MCP, using your own Orphex sign-in. The team's own
files (`.claude/agents/`) stay in your folder only.
</details>

<details>
<summary><b>Will I ever see two copies of the same agent?</b></summary>

No. Each agent is one character at its own desk. If the chief asks the same agent again, it
continues that agent, and the same character gets back to work.
</details>

## 🙏 Credits

- Pixel office: [Pixel Agents](https://github.com/pixel-agents-hq/pixel-agents) (MIT), with a roster added in [our build](https://github.com/enessgunduz/pixel-agents/tree/roster); characters by [JIK-A-4, Metro City](https://jik-a-4.itch.io/metrocity-free-topdown-character-pack)
- Agents and data: [Orphex](https://orphex.co)

## 📄 License

[Apache-2.0](LICENSE)
