---
title: "December's Deadline Rush — From Copilot Billing Changes to a New Coding-Agent Security Threat"
date: 2026-12-03
lang: en
categories: [news]
tags: [github-copilot, grok-build, openai, codex, claude-code, vs-code, security]
excerpt: "Four deadlines in one month. Copilot code-review billing defaults flip on Dec 30, and compaction laundering research exposes a new class of permission bypass in coding agents."
---

The first week of December has the AI coding tool ecosystem stacking deadlines. As of today, four major migrations land within 27 days, and a fresh security paper is questioning the entire permission model that coding agents rely on.

## GitHub Copilot: Code Review Billing Default Flips December 30

On top of the December 14 model deprecation (Claude Fable 5, Haiku 4.5, and four others) and the December 18 MAI-Code-1.1-Flash removal, Copilot code review billing will default to the organization on December 30 ([GitHub Changelog](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization)). Business and Enterprise orgs that haven't chosen a billing option will automatically shift to org billing, consuming AI Credits. Estimated per-review costs: Lite $0.25, Balanced $1.50, Max $10 ([GitHub Docs](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)). Admins must switch to Member billing before December 30 to keep the current arrangement.

Separately, Claude Opus 4.8 (fast) was deprecated across all Copilot experiences on November 30, following Anthropic's decision to end the model ([GitHub Changelog](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026)). Claude Opus 5.5 is the suggested replacement.

## Grok Build: @Build Cutover in 4 Days

SpaceX's Cursor-to-Grok-Build rebrand means @Cursor tags switch to @Build on December 7 ([9to5Mac](https://9to5mac.com/2026/11/30/spacex-gives-cursor-a-new-name-and-faster-interface/)). The terminal interface now supports Anthropic and Google models alongside open-weight families ([FourWeekMBA](https://fourweekmba.com/ai-cursor-is-now-grok-build-3-months-after-spacexs-60b-deal/)), with Grok 4.5 as the default. Score ticked up from 5 to 7 on rebrand buzz, but developer return remains tepid.

## VS Code 1.148: Dev Container Agent Sessions

VS Code 1.148 shipped experimental Dev Container agent sessions ([Windows Report](https://windowsreport.com/?p=1517293)). Docker on the host (local, SSH, WSL, or Dev Tunnel) is the only requirement — VS Code auto-creates an Ubuntu container with an Agent Host, no devcontainer config needed. A `sessions.keepAwakeWhileWorking` preview setting blocks host sleep while agents work, even after the window closes. Agent Host chat responses are roughly 30% faster on average ([ai-tldr.dev](https://ai-tldr.dev/releases/microsoft-vscode-1-148/)).

## Security: Compaction Laundering Threatens Coding-Agent Permissions

A Cloud Security Alliance research note published November 26 found that context compaction in coding agents can launder forged approvals into agent memory ([CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-coding-agent-permission-policy-drift-20261/)). Across five harnesses that flatten roles into text, injection succeeded 87–100% of the time; harnesses preserving typed role fields saw 0% success. The arXiv paper "Compaction Laundering" warns that every long-running coding agent is exposed, since compaction is mandatory for any agent that runs long enough ([arXiv](https://arxiv.org/pdf/2610.29869)).

## OpenAI: Shared Token Pool Now Live

Starting this month, Plus, Pro, and Business subscribers draw both ChatGPT and Codex usage from a single token-based allowance ([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-codex-shared-usage-limits/)). Pool size remains undisclosed, and community pushback continues ([community.openai.com](https://community.openai.com/t/codex-limits-spark-frustration-among-subscribers/1390408)).

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | Token pool merge live, pool size undisclosed |
| Claude Code | 99 | — | v2.1.333 REVIEW.md, mod streaming |
| Codex CLI | 99 | — | v0.172.0, shared limits controversy continues |
| Antigravity | 99 | — | Steady |
| Claude AI | 99 | — | Opus 4.8 (fast) deprecated from Copilot |
| GH Copilot | 99 | — | Model deprecation D-11, billing default D-27 |
| Windsurf | 89 | — | Devin Desktop stable |
| Aider | 68 | — | Maintenance mode |
| Cursor/Grok Build | 7 | ↑2 | @Build cutover D-4, third-party models added |
| Gemini CLI | 1 | — | Replaced by Antigravity CLI |

The keyword for December is "migration." Copilot model deprecations, billing changes, and the Grok Build transition are all landing simultaneously, making year-end planning critical for enterprise teams. Add compaction laundering to the mix, and every team running coding agents should be auditing their permission configurations now.
