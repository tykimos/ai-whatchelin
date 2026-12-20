---
title: "GPT-5.6 Retirement D-3, Claude Code Ships MCP Skills GA"
date: 2026-12-20
lang: en
categories: [news]
tags: [openai, gpt-5-6, claude-code, github-copilot, gpt-6-3-astra, grok-build, jules]
excerpt: "GPT-5.6 Sol and Terra retire in 3 days. Claude Code makes MCP Skills generally available. Copilot rolls out GPT-6.3 Astra."
---

GPT-5.6 Sol and Terra retire in just three days. Year-end migration deadlines are stacking up, and while teams prepare, Claude Code has graduated MCP Skills to GA and GitHub Copilot is expanding GPT-6.3 Astra access.

## Claude Code: MCP Skills Go GA

Claude Code v2.1.353, released December 18, promotes MCP server-based Skills from beta to general availability ([ai-tldr.dev](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-353/)). The feature first appeared in v2.1.332 in November as a beta ([fourweekmba.com](https://fourweekmba.com/ai-claude-code-gets-mcp-server-skills-7-days-after-vs-code/)). The release also adds a shortcut to deny blocked sites or commands, displays auto mode block rules, and includes batch rewind, MCP, and sandbox bug fixes. Skills are on by default for Pro, Max, and Ultra plans; Bedrock, Vertex, and Foundry deployments require admin enablement.

## OpenAI: GPT-5.6 Sol and Terra — D-3

On December 23, GPT-5.6 Sol leaves Chat, Work, and Codex while Terra exits Work and Codex ([Magica](https://magica.com/news/openai-gpt-5-6-sol-terra-december-deprecation)). Existing threads auto-migrate to GPT-6.2 Sol or GPT-6.1 Terra, but any workflows relying on model-specific behavior need pre-migration testing ([Orbilontech](https://orbilontech.com/gpt-5-6-retirement-what-to-test/)). Daybreak Blue users and UAE workspaces may see exceptions. Teams should open new threads on replacement models before the weekend.

## GitHub Copilot: GPT-6.3 Astra Rolling Out

GPT-6.3 Astra has been generally available in Copilot since December 11 for Pro+, Max, Business, and Enterprise users ([letsdatascience.com](https://letsdatascience.com/news/github-makes-openais-gpt-63-astra-generally-available-in-cop-842f0dfe)). GitHub reports it matches or exceeds GPT-6.2 Astra on terminal tasks with lower token consumption and fewer steps, and catches nearly twice as many real issues as GPT-6.1 Sol in code review ([alphasignal.ai](https://alphasignal.ai/news/github-ships-gpt-6-3-astra-to-copilot-catching-twice-as-many-code-bugs)). The 30% code review discount has 11 days left through December 31 — automatic reviews don't turn off when the promo ends, so plan accordingly.

## Google Jules: D-11 — Full Shutdown Countdown

Jules has been read-only since November 11 and shuts down completely on December 31 ([TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)). Session data and settings can only be exported before the shutdown, and CI pipelines calling the Jules API or CLI will also break ([LeanOps Tech](https://leanopstech.com/blog/jules-shutdown-export/)). Google points users to Antigravity as the successor platform.

## Grok Build: Rebrand Recovery Day 12

Grok Build (formerly Cursor) edged up to 41, marking its twelfth consecutive day of post-rebrand recovery ([TestingCatalog](https://testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window)). The Build Live Apps feature lets users deploy web apps from a prompt ([TechRepublic](https://www.techrepublic.com/article/news-cursor-build-live-apps-features-pricing-security/)), but rebuilding developer community trust after the brand switch remains a longer road.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-5.6 retirement D-3 |
| Claude Code | 99 | — | v2.1.353 MCP Skills GA |
| Codex CLI | 99 | — | Shared usage pool rollout continuing |
| GH Copilot | 99 | — | GPT-6.3 Astra rolling out, review discount 11 days |
| Antigravity | 99 | — | Absorbing Jules, D-11 |
| Claude AI | 99 | — | Steady ops |
| Windsurf | 89 | — | Steady ops |
| Aider | 68 | — | Maintenance mode |
| Cursor | 41 | ↑2 | Grok Build recovery day 12 |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

Year-end migration deadlines are converging. Use the weekend to test GPT-5.6 workflow replacements and finish Jules data exports before the holidays.
