---
title: "Sonnet 4.6 Leaves Claude Code Today — Duet Goes Default on Team Plans, MAI-Code D-1"
date: 2026-12-17
lang: en
categories: [news]
tags: [anthropic, claude-code, sonnet-4-6, claude-duet, github-copilot, mai-code, openai, codex-cli, grok-build]
excerpt: "Anthropic removes Sonnet 4.6 from the Claude Code model list as promised. On the same day, Claude Duet becomes the default on Team plans, and GitHub Copilot's MAI-Code-1.1-Flash retirement is tomorrow."
---

Anthropic removed Sonnet 4.6 from the Claude Code model selector today as scheduled ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Pro, Max, and Ultra subscribers are affected; Team, Enterprise, and the API are not. On the same day, Claude Duet became the default on Team plans, and GitHub Copilot's MAI-Code-1.1-Flash retirement is now just one day away.

## Anthropic: Sonnet 4.6 Officially Gone from Claude Code

Sonnet 4.6 first disappeared from the chat model selector on December 8, and today it left Claude Code as well ([Notebookcheck](https://notebookcheck.net/Claude-drops-Sonnet-4-6-today-What-happens-to-your-chats-and-tasks.1471613.0.html)). Existing sessions may not auto-switch, so run `/model` and select Sonnet 5.5 manually ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Sonnet 4.6 was a workhorse in Claude Code for much of the second half of 2026, so expect some migration friction in the developer community.

## Claude Duet: Default on Team Plans

Claude Duet is now enabled by default on Team plans starting today ([FourWeekMBA](https://fourweekmba.com/ai-claude-duet-leaves-preview-after-50-days-at-no-extra-cost/)). It launched as a research preview on October 21, went GA on December 10, and now reaches full deployment 50 days later. The EEA, UK, and Switzerland remain excluded ([UC Today](https://uctoday.com/in-brief/anthropic-opens-claude-duet-to-team-plans-in-150-countries)). Since the proactive agent automatically checks email, calendars, and connected tools, Team admins should review data access scopes.

## GitHub Copilot: MAI-Code-1.1-Flash D-1

MAI-Code-1.1-Flash retires from all Copilot experiences tomorrow, December 18 ([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). The successor is MAI Code 2 Flash, and Enterprise administrators may need to enable it through their model policy. The GPT-5.6 Sol/Terra retirement (12/23) is also just six days out.

## OpenAI: Unified Usage Pool Rollout Continues

The merged ChatGPT + Codex usage allowance continues rolling out across mobile, web, and desktop ([OpenAI Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)). Community pushback over coding tasks consuming conversation limits persists. The latest Codex CLI release (rust-v0.174.0) adds `codex --cloud` to start cloud chats from the terminal and `codex resume --cloud` to pick them up again ([Havoptic](https://www.havoptic.com/r/openai-codex-rust-v0.174.0)).

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | Unified usage pool rolling out |
| Claude Code | 99 | — | Sonnet 4.6 removed today, Sonnet 5.5 switch required |
| Codex CLI | 99 | — | rust-v0.174.0 cloud chat, GPT-6.3 Astra default |
| GH Copilot | 99 | — | MAI-Code D-1, GPT-5.6 D-6 |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Duet default on Team plans |
| Windsurf | 89 | — | Devin Desktop stable ops |
| Aider | 68 | — | Maintenance mode |
| Cursor | 35 | ↑2 | Grok Build settling in |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

Sonnet 4.6's removal and Duet's Team default landing on the same day means Anthropic users face simultaneous model migration and proactive-agent onboarding. Add tomorrow's MAI-Code retirement and GitHub Copilot teams are busy too — the year-end deprecation wave shows no sign of slowing.
