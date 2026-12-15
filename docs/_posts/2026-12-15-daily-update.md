---
title: "Post-Purge Day One — Sonnet 4.6 D-2, the Year-End Model Retirement Countdown Accelerates"
date: 2026-12-15
lang: en
categories: [news]
tags: [github-copilot, claude-code, openai, anthropic, cursor, grok-build]
excerpt: "The first weekday after Copilot's 6-model purge. Sonnet 4.6 leaves Claude Code in D-2, MAI-Code-1.1-Flash in D-3, GPT-5.6 Sol/Terra in D-8. The year-end AI coding tool landscape reshuffle is accelerating."
---

Yesterday (December 14) GitHub officially removed six models from Copilot: Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, and Kimi K3 ([GitHub Blog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)). Today is the first weekday without those legacy models, and Enterprise/Business customers are now working with auto-enabled replacements (Fable 5.2, Haiku 5.5, Gemini 4 Hydrogen, etc.). Kimi K3's replacement remains unannounced ([SmartScope](https://smartscope.blog/en/blog/github-copilot-6-models-deprecated-december-14-2026-2026/)).

## GitHub Copilot: Day One After the Purge + Programmatic Tool Calling Gains Traction

With the unprecedented 6-model cleanup complete, the focus this week shifts to programmatic tool calling, which entered public preview on December 10 ([GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/programmatic-tool-calling)). The feature lets Copilot execute short programs that batch multiple tool calls, reducing round trips to the model, and is available opt-in for all paid plans. The next retirement target is MAI-Code-1.1-Flash on December 18 (D-3).

## Anthropic: Sonnet 4.6 Leaves Claude Code in D-2

Sonnet 4.6 is scheduled for removal from the Claude Code model list on December 17 (D-2) for Pro, Max, and Ultra subscribers ([Anthropic Support](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list)). Users on those plans should switch to Sonnet 5.5 via `/model` — sessions started on Sonnet 4.6 may not auto-migrate. The model already left the chat and Cowork selectors on December 8, making Claude Code the last holdout. Full API retirement is not before February 17, 2027 ([Platform Docs](https://platform.claude.com/docs/en/about-claude/model-deprecations)). Opus 5.6/Sonnet 5.6 remain unconfirmed, with Kalshi pricing the odds of a pre-December 25 release at 54% ([qcode](https://qcode.cc/en/claude-sonnet-5-6-release-date)).

## OpenAI: GPT-6.3 Astra Rollout Continues, GPT-5.6 D-8

GPT-6.3 Astra continues rolling out to ChatGPT Plus, Pro, Business, Enterprise, and Edu accounts ([BeInsure](https://beinsure.com/news/openai-updates-codex-with-gpt-6-3-astra/)). At $8/$40 per million tokens with the new 24-hour Persistent Mode, it represents a significant upgrade ([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)). GPT-5.6 Sol and Terra are set for retirement on December 23 (D-8), with the Codex model picker already dropping them on December 2 ([DigitalApplied](https://www.digitalapplied.com/blog/codex-gpt-5-6-sol-terra-retired-december-23-switch)).

## Cursor / Grok Build: Slow Recovery Continues

Two and a half weeks after SpaceXSI rebranded Cursor to Grok Build ([WebProNews](https://www.webpronews.com/spacex-renames-cursor-to-grok-build/)), the popularity score ticks up to 31. Despite the rewritten Agents Window and 3x responsiveness improvement, the gap with Claude Code and Codex CLI remains vast. A gradual rebound is expected as rebranding confusion settles, but recovery will take time.

## Market Pulse

| Tool | Score | Δ | Signal |
|---|---|---|---|
| ChatGPT | 99 | — | GPT-6.3 Astra going wide |
| Claude Code | 99 | — | 32.2M installs, async tools settling |
| Codex CLI | 99 | — | GPT-6.3 Astra default, persistent mode |
| GH Copilot | 99 | — | 6-model purge complete, tool calling preview |
| Antigravity | 99 | — | Gemini 4 Neon stable |
| Claude AI | 99 | — | Opus 5.6 unconfirmed, Kalshi 54% |
| Windsurf | 89 | — | Devin Desktop in stable ops |
| Aider | 68 | — | Maintenance mode |
| Cursor | 31 | ↑2 | Grok Build rebrand week 2.5, slow recovery |
| Gemini CLI | 1 | — | Fully replaced by Antigravity CLI |

The year-end AI coding tool retirement countdown is now in full swing. Sonnet 4.6 (D-2), MAI-Code-1.1-Flash (D-3), and GPT-5.6 Sol/Terra (D-8) are set to disappear in quick succession, fundamentally reshaping model lineups. The key concern for developers during this transition: check whether your existing sessions will auto-migrate — especially Sonnet 4.6 users who may need to manually switch via `/model` to avoid session interruptions.
