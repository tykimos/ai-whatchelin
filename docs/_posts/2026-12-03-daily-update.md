---
title: "Three Deadlines in 15 Days — Copilot Model Purge, @Build Cutover, and Token Pool Merge All Land This Month"
date: 2026-12-03
lang: en
categories: [news]
tags: [github-copilot, grok-build, openai, codex, claude-code, anthropic]
excerpt: "@Build transition on Dec 7, Copilot 6-model deprecation on Dec 14, MAI-Code-1.1-Flash removal on Dec 18 — three major migrations converge in the next 15 days. Meanwhile, OpenAI's ChatGPT-Codex shared token pool goes live this month amid continued developer pushback."
---

The first week of December brings a tense countdown for the AI coding tool ecosystem. Three major migration deadlines land within 15 days of each other, and both enterprise teams and individual developers need to prepare now.

## December 7: @Cursor → @Build Transition

Following SpaceX's November 30 rebrand of Cursor to Grok Build, teams using @Cursor mentions in Slack, GitHub, Linear, and Jira must switch to @Build by December 7 ([9to5Mac](https://9to5mac.com/2026/11/30/spacex-gives-cursor-a-new-name-and-faster-interface/)). With just 4 days left, any CI pipelines or integrations referencing the old tag need updating. Grok Build's score ticked up from 5 to 7 on rebrand buzz, but the absence of OpenAI models and lock-in concerns continue to suppress developer return ([Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/cursor-name-gone-spacex-just-180245367.html)).

## December 14: GitHub Copilot 6-Model Mass Deprecation

GitHub will remove Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, and Kimi K3 from all Copilot experiences on December 14 ([GitHub Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). Replacement models (Claude Fable 5.2, Claude Haiku 5.5, Gemini 4 Hydrogen, etc.) are auto-enabled for Business and Enterprise customers, but admins who disabled the global default must manually enable them ([SmartScope](https://smartscope.blog/en/blog/github-copilot-6-models-deprecated-december-14-2026-2026/)). Annual individual subscribers retain Claude Haiku 4.5. A second wave follows on December 18 when MAI-Code-1.1-Flash is replaced by MAI Code 2 Flash.

## OpenAI: Shared Token Pool Backlash Continues

Starting this month, Plus, Pro, and Business subscribers draw both ChatGPT and Codex usage from a single token-based allowance ([TechRepublic](https://www.techrepublic.com/article/news-chatgpt-codex-shared-usage-limits/)). OpenAI has not disclosed the pool size, and community pushback remains fierce — developers argue that heavy Codex sessions will eat into their ChatGPT budget, effectively reducing capacity for users of both products ([community.openai.com](https://community.openai.com/t/codex-limits-spark-frustration-among-subscribers/1390408)).

## Tool Updates: Claude Code v2.1.332, Codex CLI v0.172.0

Claude Code v2.1.332 introduced MCP server skills in beta and a new PreSkillShellCommand hook ([havoptic.com](https://www.havoptic.com/r/claude-code-2.1.332)). Codex CLI v0.172.0 added lazy MCP startup (activates on first use) and slash tab-completion ([codex.danielvaughan.com](https://codex.danielvaughan.com/2026/11/25/codex-cli-v0172-stable-lazy-mcp-startup-slash-tab-complete-bedrock-cross-platform-remote/)).

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | Token pool merge imminent, pool size undisclosed |
| Claude Code | 99 | — | v2.1.332 MCP skills beta, Managed Agents beta |
| Codex CLI | 99 | — | v0.172.0, shared limits controversy continues |
| Antigravity | 99 | — | Steady |
| Claude AI | 99 | — | Opus 5.6 delayed, ANT trading on Nasdaq |
| GH Copilot | 99 | — | Deprecation D-11, MAI-Code D-15 |
| Windsurf | 89 | — | Devin Desktop stable |
| Aider | 68 | — | Maintenance mode |
| Cursor/Grok Build | 7 | ↑2 | @Build cutover D-4, rebrand buzz rising |
| Gemini CLI | 1 | — | Consumer access retired |

Grok Build's score is inching up but remains in single digits. The real story this month is the simultaneous upheaval at two major platforms — Copilot's model rotation and OpenAI's token merge will reshape the daily developer experience before year's end.
