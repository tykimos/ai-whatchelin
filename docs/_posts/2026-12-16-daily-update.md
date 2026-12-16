---
title: "Sonnet 4.6 D-1 Countdown — Tomorrow It Leaves Claude Code"
date: 2026-12-16
lang: en
categories: [news]
tags: [anthropic, claude-code, github-copilot, openai, codex-cli, grok-build, mai-code]
excerpt: "Sonnet 4.6 has less than 24 hours left in Claude Code's model list. With MAI-Code-1.1-Flash at D-2 and GPT-5.6 at D-7, the year-end model retirement wave is peaking — and developers are scrambling to migrate."
---

Sonnet 4.6 has less than 24 hours before it disappears from Claude Code. On December 17, it will be removed from the model list for Pro, Max, and Ultra plan users, and sessions already running on it may not auto-switch ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Three models are retiring in rapid succession this week alone.

## Anthropic: Sonnet 4.6 D-1 — The Final Day

Today is the last day to select Sonnet 4.6 in Claude Code. Anthropic recommends Sonnet 5.5 as the replacement, accessible via `/model` ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Team and Enterprise plans retain access for now, and full API retirement is not before February 17, 2027 ([Platform Docs](https://platform.claude.com/docs/en/about-claude/model-deprecations)). Opus 5.6 and Sonnet 5.6 remain unconfirmed — Kalshi prediction markets price pre-December 25 release odds at 54% ([qcode](https://qcode.cc/en/claude-sonnet-5-6-release-date)).

## GitHub Copilot: MAI-Code-1.1-Flash D-2 + GPT-6.3 Astra Settling In

MAI-Code-1.1-Flash retires from all Copilot experiences on December 18 (D-2), replaced by MAI Code 2 Flash ([GitHub Blog](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december)). GPT-6.3 Astra has been generally available across Copilot since December 11, optimized for agentic coding and long-running tasks ([Let's Data Science](https://letsdatascience.com/news/github-makes-openais-gpt-63-astra-generally-available-in-cop-842f0dfe)). Programmatic tool calling is now opt-in for all paid plans ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)).

## OpenAI: GPT-5.6 D-7 + Shared Limits Still Unresolved

The GPT-5.6 Sol and Terra retirement on December 23 (D-7) is now one week away. Codex already removed both models from the picker for most users; existing threads keep working until the 23rd ([DigitalApplied](https://www.digitalapplied.com/blog/codex-gpt-5-6-sol-terra-retired-december-23-switch)). The ChatGPT-Codex shared usage limit controversy remains unresolved — community forums continue demanding separate limits ([OpenAI Community](https://community.openai.com/t/please-reverse-the-shared-usage-limits-between-chatgpt-and-codex/1427111.md)). Tibo Sottiaux confirmed Pro 200 allowances will be preserved ([TheNewStack](https://thenewstack.io/openai-chatgpt-codex-shared-limits/)).

## AI Hulud: Security Audits Still Needed

The fallout from the December 7 AI Hulud supply-chain attack continues. Over 400 repositories were compromised, and the Cloud Security Alliance maintains warnings about persistence mechanisms targeting AI coding agent config files ([CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-shai-hulud-ai-coding-assistant_20260918-csa-styled/)). Audit `.claude/`, `.gemini/`, `.cursor/`, and `.vscode/tasks.json` in all repositories immediately ([CyberSecurityNews](https://cybersecuritynews.com/ai-hulud-malware)).

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra stable, shared limits unresolved |
| Claude Code | 99 | — | Sonnet 4.6 D-1, migration required |
| Codex CLI | 99 | — | GPT-5.6 D-7, GPT-6.3 Astra operational |
| GH Copilot | 99 | — | MAI-Code D-2, GPT-6.3 Astra GA |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Opus 5.6 unconfirmed, Kalshi 54% |
| Windsurf | 89 | — | Devin Desktop stable ops |
| Aider | 68 | — | Maintenance mode |
| Cursor | 33 | ↑2 | Grok Build multiplayer settling in |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

This week marks the peak of the year-end model retirement wave. Sonnet 4.6 goes tomorrow, MAI-Code-1.1-Flash the day after, GPT-5.6 next week — developers face a triple migration alongside ongoing AI Hulud security audits.
