---
title: "Copilot's 6-Model Purge Is Live — Claude Code Hits 32.2M Installs, Async Tools GA, GPT-6.3 Astra Goes Wide"
date: 2026-12-14
lang: en
categories: [news]
tags: [github-copilot, claude-code, openai, codex, cursor, grok-build, anthropic]
excerpt: "Today GitHub removes 6 models from Copilot in its largest single-day cleanup ever. Claude Code crosses 32.2M VS Code installs, Anthropic ships async tools to GA, and GPT-6.3 Astra expands across all paid ChatGPT tiers."
---

Today (December 14) is the day GitHub's announced Copilot model cleanup takes effect. Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, and Kimi K3 — six models total — are being removed from chat, inline edits, agent mode, and code completions across all Copilot experiences ([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). Enterprise and Business customers get auto-enabled replacements: Fable 5.2, Haiku 5.5, Gemini 4 Hydrogen, Gemini 4 Carbon, and Grok 4.7, but Kimi K3 has no named replacement yet ([SmartScope](https://smartscope.blog/en/blog/github-copilot-6-models-deprecated-december-14-2026-2026/)). Individual annual subscribers retain Haiku 4.5 access.

## GitHub Copilot: Largest Model Cleanup in History + Programmatic Tool Calling

Removing six models at once is unprecedented for Copilot. The same week brought programmatic tool calling in public preview (Dec 10), image generation GA (Dec 10), code review severity filters (Dec 9), and Copilot Evals public preview — GitHub is modernizing the platform while shedding legacy models ([GitHub Changelog](https://blog.github.com/changelog/?label=copilot)). Programmatic tool calling lets Copilot execute a short program that batches multiple tool calls, reducing round trips to the model, and is available opt-in for all paid plans ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)). The next retirement target is MAI-Code-1.1-Flash on December 18.

## Claude Code: 32.2M VS Code Installs, Sonnet 4.6 D-3

Claude Code has reached 32.2 million installs on the VS Code Marketplace, making it one of the most-installed AI coding extensions just 543 days after launch ([FourWeekMBA](https://fourweekmba.com/ai-claude-code-reaches-32-2m-vs-code-installs-in-543-days)). Sonnet 4.6's removal from Claude Code is scheduled for December 17 (D-3) ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)), while Opus 5.6 and Sonnet 5.6 remain unconfirmed — Kalshi market prices put a 54% chance on release before December 25 ([qcode](https://qcode.cc/en/claude-sonnet-5-6-release-date)). The current lineup stays at Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5.

## Anthropic: Async Tools Ship to GA

On December 9, Anthropic released async tools to general availability for the Messages API and Managed Agents ([Anthropic Blog](https://claude.com/blog/async-tools)). This lets agents continue working while slow tool calls (deploys, external APIs, etc.) execute in the background, dramatically improving agent loop efficiency. Available on Claude Opus 4.8 and newer, you enable it by setting `async_tools: {"type": "enabled"}` at session creation ([Platform Docs](https://platform.claude.com/docs/en/managed-agents/async-tools)). In Claude Code, v2.1.337 also added the ability to install plugins directly from a git URL ([Havoptic](https://www.havoptic.com/r/claude-code-2.1.337)).

## OpenAI: GPT-6.3 Astra Goes Wide, 20% Price Cut

GPT-6.3 Astra is now rolling out to ChatGPT Plus, Pro, Business, Enterprise, and Edu accounts ([BeInsure](https://beinsure.com/news/openai-updates-codex-with-gpt-6-3-astra/)). At $8/$40 per million tokens it is 20% cheaper than GPT-6.2 Astra, and it scored 67.3% on Terminal-Bench 4.1 — ahead of Claude Fable 5.2 at 65.8% ([SD Times](https://sdtimes.com/ai/openai-unveils-gpt-6-3-astra-a-faster-smarter-ai-partner-for-complex-work/)). The new 24-hour Persistent Mode in Codex CLI and the API lets a single request run for hours ([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)). GPT-5.6 Sol and Terra are set for retirement on December 23 ([Releasebot](https://releasebot.io/updates/openai)).

## Cursor → Grok Build: First Full Week of the Rebrand

SpaceXSI officially renamed Cursor to Grok Build on November 30, and as of December 7 `@Cursor` mentions in Slack and GitHub should switch to `@Build` ([TestingCatalog](https://testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window)). The desktop app's Agents Window has been rewritten to be 3x more responsive, and existing chats and access remain intact ([WebProNews](https://www.webpronews.com/spacex-renames-cursor-to-grok-build/)). The popularity score ticks to 29, continuing its slow recovery.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra going wide |
| Claude Code | 99 | — | 32.2M installs, async tools GA |
| Codex CLI | 99 | — | GPT-6.3 Astra default, v0.177.1 |
| GH Copilot | 99 | — | 6-model retirement D-Day, tool calling preview |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Opus 5.6 delayed, Kalshi 54% |
| Windsurf | 89 | — | Devin Desktop in stable ops |
| Aider | 68 | — | Maintenance mode |
| Cursor | 29 | ↑2 | Grok Build rebrand week one, slow recovery |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

This week is the densest transition period of the year: Copilot's 6-model purge (today), Sonnet 4.6 (Dec 17), MAI-Code-1.1-Flash (Dec 18), and GPT-5.6 Sol/Terra (Dec 23) form a chain of retirements that will fundamentally reshape the AI coding tool model landscape by year's end. Anthropic's async tools GA is a quieter but potentially more consequential release — it changes how agent loops work at a fundamental level, and deserves attention beyond the model retirement noise.
